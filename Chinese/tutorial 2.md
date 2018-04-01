## 自己动手开发DApp（去中心化应用）其二

### 书接上文
上期《[自己动手开发DApp（去中心化应用）其一](https://zhuanlan.zhihu.com/p/33967047)》为止，我们已经写了一个简单的Node.js express服务器和一个简单的智能合约。express的服务器功能完全是为智能合约服务的，也就是根据用户的请求，部署、连接智能合约以及调用其中的函数。而目前我们的智能合约只能存储一个共享的字符串而已。是时候拓展下它的功能了。

### 加什么功能？
没有应用场景怎么给App提需求？让我们假设一个场景，就用上次文章中提到的社交应用的例子。社交应用最基本的需求之一就是用户之间发送消息。那么参照传统社交应用不同用户之间通过服务器中转传递信息，对应的DApp版本实际上就是不同用户之间借由智能合约中转传递信息。

这里有一个非常重要的问题需要关注：安全性，这里主要指的是其中的机密性方面。对于一个传统的社交软件来说，即便在应用层（如果按照OSI七层模型则是会话层以上）不进行任何的数据加密，也可以依赖低层的安全协议保障用户的数据不被泄漏。因为正常情况下只有服务器的拥有者和管理者能够读取这些数据。当然对于存储在服务器端数据本身的保护就是另一码事了，完全脱离了我们讨论的范畴。

但是在智能合约中，一切大不相同。因为没有一个服务器统一存储用户的数据，数据，包括程序的运行状态存储在区块链之上，所有人都是可以读取的。因此对于有机密性需求的数据，必须在所谓的“链下”，也就是数据进入区块链之前对数据进行加密。

还记得我们在上一篇中安装的cryptico包吗？它提供了较为简单易用的密码学常见操作的api，主要是使用AES和RSA进行的加密、解密、签名、认证操作。这里不得不吐槽一下JavaScript环境的混乱。我本来天真地以为密码学的常见操作在JavaScript或者至少是Node的内建模块中应该有实现得很好的了。结果发现Node的内建模块中的确有一个crypto模块，但是它写得稍微底层了点，自己用起来要多写不少东西。这还算正常，最让我不理解的是它居然没有内建RSA密钥对的生成API（别跟我说Diffie–Hellman相关的那些，不是一回事）。然后我在npm上搜索了一番，发现七七八八好多长相不同，调用姿势各异的密码学相关模块。简单尝试几个之后发现cryptico相对来讲比较符合我们的需求，于是就在这里使用它了。

### 正式开工！
首先修改智能合约部分

之前我们存储的内容只是一个测试用的字符串，我们简单地吧它拓展成一个字符串数组：

```solidity
    // the actual storage of the records
    string[1000000] records;
    uint recordCount;
```

这里可能就有人要问了，为什么要定义一个固定大小的数组而不是使用动态类型？其实我也很希望能定义动态数组，问题在于solidity目前版本还不支持二维及以上的动态数组。而这个貌似一维的数组中，实际上string类型是有字符组成的动态数组。所以目前我们要么让每条记录的大小有限制（不使用string而使用类似与byte32这样的固定尺寸类型），要么让记录总数有限。之后我会专门说怎么解决这个问题的，现在暂时假设这个固定大小的数组够用。

那么怎么确定这些记录中哪些是发往哪个用户的呢？在区块链中用户是用地址作为唯一的公开标识符的，因此我们可以创建一个从地址到记录索引的映射。于此同时，为了向一个用户发送加密信息，需要知道目标用户的公钥。公钥顾名思义就是要公开出去的，区块链去中心化存储的特性恰好方便公钥的广播。只要将公钥也存储到智能协议中就可以了。

```solidity
    // a table of the rsa public keys that makes it easy to send encrypted records
    mapping(address => string) RSAPubKeys;
    // tells the ownership of the records
    mapping(address => uint[]) recordIndices;
```

对应的，我们需要获取和设置公钥的函数：

```solidity
    function getPubKey(address _target) public constant returns (string) {
        return RSAPubKeys[_target];
    }

    function setPubKey(string _pubKey) public {
        RSAPubKeys[msg.sender] = _pubKey;
    }
```

可能有人要问设置公钥的函数中为什么没有目标地址作为参数。仔细想想的话会发现，用户应该只能设置自己的公钥，否则随意篡改别人的公钥（比如说改成自己的）就等于可以解密他人的信息了。而msg.sender变量中存储的就是调用该函数的用户地址。

接下来我们修改myRead和myWrite函数为：

```solidity
    // this is a constant function, which means it doesn't change the state of the contract.
    // constant function call doesn't need any synchronization so no mining process is needed for it.
    function readRecordOf(address _target, uint _id) public constant returns(string) {
        uint[] storage _indices = recordIndices[_target];
        if(_id >= _indices.length) {
            return '';
        } else {
            return records[_indices[_id]];
        }
    }

    // this function changes the state of the contract, note that if you want to return something from it, use events
    function setRecord(address _target, string _record) public {
        recordIndices[_target].push(recordCount);
        records[recordCount] = _record;
        recordCount++;
        newRecord(recordCount);
    }
```

先看readRecordOf，它接受两个参数，目标用户的地址和记录的id，这里记录id就是一个简单递增的值。实际上如果只允许用户查询自己的记录地址参数也可以像之前一样用msg.sender替代。storage关键字显式指明我们定义的变量是指向实际存储的一个引用而非重新开辟存储空间。

setRecord类似，接受目标用户的地址和存储内容作为参数，其中内容应该是加密后的字符串。这里出现了一个类似函数调用的东西newRecord(recordCount)。实际上它并不是函数调用，而是设置事件。实践本身的定义如下：

```solidity
   event newRecord(uint indexed _i);
```

上一篇中提到过改变合约状态的函数并不能用return返回值，那么我如果想要在修改合约的存储内容后检查下有没有修改成功该怎么办呢？这时候就需要用到event。event的用途其实不止这个，用到的时候再说。这里我们只关心它的“参数”。“参数”中indexed关键字从字面意思上来看是给事件一个索引。这个索引在事件监听中的主要作用是作为过滤的键值。此外加和不加indexed关键字还会影响返回值作为什么项出现在event对象中，详情参考官方文档。我们这里只使用最基本的功能也就是当“return”用。

最后别忘了修改构造函数：

```solidity
    // like classes smart contract has a constructor, this is called when an instance of the contract is deployed
    function myContract(string _pubKey) public {
        // initializing code
        recordCount = 0;
        RSAPubKeys[msg.sender] = _pubKey;
    }
```

实际上初始值置零在solidity里理论上是多余的，但是为了防止奇怪的bug出现（毕竟这些东西还在开发阶段很不稳定）还是加上安慰安慰自己。

然后修改服务器部分

先把新需求的cryptico加上：

```ecmascript 6
import cryptico from 'cryptico';
```

定义新变量（公钥和私钥）：

```ecmascript 6
let rsaPrivateKey = null;
let rsaPublicKey = null;
```

在用户登录的时候根据其账户的私钥生成RSA密钥对：

```ecmascript 6
api.post('/login', (req, res) => {
  ...
  rsaPrivateKey = cryptico.generateRSAKey(privateKey, 1024);
  rsaPublicKey = cryptico.publicKeyString(rsaPrivateKey);
  ...
});
```

之后改写写入记录部分的函数，这里要注意先获取目标用户的公钥用于加密，然后再写入记录：

```ecmascript 6
// write some content into the smart contract storage
api.post('/write', (req, res) => {
  let content = req.body['content'];
  let target = req.body['address'];

  contractInstance.methods.getPubKey(target).call(
  ).then((pubKey) => {
    console.log('pubKey:' + pubKey);

    let encrypted = cryptico.encrypt(content, pubKey);

    console.log(encrypted.cipher);

    // use 'send' for non constant functions
    contractInstance.methods.setRecord(target, encrypted.cipher).send({
      from: accountAddress,
      gas: '1500000'
    }).on('transactionHash', (hash) => {
      console.log('hash: ' + hash);
    }).on('confirmation', (confirmationNumber, receipt) => {
      console.log('confirmationNumber: ' + confirmationNumber);
      res.json(receipt.events);
    }).on('error', console.error);
  });
});
```

接下来是读取记录的函数：

```ecmascript 6
// read some content from the smart contract storage
api.post('/read', (req, res) => {
  let retObj = [];
  let target = req.body['address'];

  // read all records of the target recursively
  let helper = (i) => {
    contractInstance.methods.readRecordOf(target, i).call(
    ).then((encrypted) => {
      if (encrypted === '') {
        console.log('nothing left');
        res.send(retObj);
      } else {
        let record = cryptico.decrypt(encrypted, rsaPrivateKey);
        retObj.push({
          'id': i,
          'record': record
        });
        console.log(i);
        helper(i + 1);
      }
    });
  };

  helper(0);
});
```

对于异步编程不熟悉的读者看到这里可能会比较困扰。这里我们定义了一个叫helper的局部函数，并且传入0作为参数调用它。在helper里面才是看似比较正常的合约函数调用和响应请求。这是为什么呢？

考虑这样一个问题，如果我们想一次性返回目标用户的所有记录该怎么做？大多数人首先想到的可能是“这有啥难的循环调用contractInstance.methods.readRecordOf 不就完事了吗？”如果读者亲自尝试一下就会发现函数的执行顺序会和直觉上大不相同。JS 异步是个很大的话题，这里肯定是不能完全写清楚的。我们暂时就这么理解，为了保证逐一读取记录并且在全读完之后在将响应发送回前端，这里采用递归的形式实现。

硬要说的话配合Promise或者ES7中新增的async/await关键字使用的确可以写成“循环”的形式，但是那会让代码的重点偏离主题。另外由于现阶段在绝大多数地方找到的样例、文档都是我现在写的这中形式的（甚至是更加过期的0.x.x版本的语法），为了读者的参考方便我暂时用这种递归调用回调函数的方式实现循环。我相信随着web3.js API 的更新也会逐渐加强对这些语法糖的支持，届时我会考虑重写这部分的代码。

### 测试部分
上一篇中由于篇幅等原因我没有把完整的测试过程给出，只是给出了github链接。这次的内容对应branch [version0.1](https://github.com/congxinUSC/Web3Study/tree/version0.1)。

首先启动之前全局安装好的testrpc来提供一个虚拟的区块链运行环境：

```$ testrpc -u 1,2 -g 1```

参数 -u 1,2 表示解锁前两个帐号（在我使用的版本中默认情况下帐号都是解锁的，这里只是以防万一），-g 1表示将油价定为 1 wei 防止出现跑程序“没油钱”的尴尬局面。

启动后，应该能在终端中看到：
```shell
EthereumJS TestRPC v6.0.3 (ganache-core: 2.0.2)

Available Accounts
==================
(0) 0x87d33e486eb9773f905662cd05e7bbe85d0d1b28
(1) 0x139afc8e6a830eab4032952e0868d8df15372486
(2) 0x3c17712d7dfb4f9d91c29257b854d4fe5d2b6728
(3) 0xc91e3558c3a079c37fae5e977d05a15f13722f7a
(4) 0xc8702bed72b8e0fa950a0a6e25ac45034a4ada3d
(5) 0xeae9e87b585f966a489431148d18861709d1407c
(6) 0xd275b82373a1b3b34251f0d7809cac0fa8c3d65e
(7) 0xf2633c527090780d4bb0c4af12b1ca5d36ffc86c
(8) 0x2f030f2d03d7345025fc960223231296af21b409
(9) 0xc35749622ebd1e2ac7ad4a7ea1ca6c86ab67806c

Private Keys
==================
(0) fb7e95aa6f9b1333d6378001bed9956afb16ec6f36e111c32023f5fd8e8a7121
(1) 12f5bb1ac04b261391e8930024d5cac0edbcc4aa42fc2f6bfb8bcc75cb8c35f9
(2) 231d1231bdaf1e6f6477afbf9744ea1b4a585c3ecc481e42c29c37ba3c6aa918
(3) 213fe988c74e27b10b81e86e4926c581754188d70e6bce56c872aa7b7a297c72
(4) e492f6e25d74a6b1929bd1bab7465cb3a283aafe3d0e9a929e725fb02794622b
(5) 1a1e2485a1dcebc20d0ae3dc8de2e61165521d430480d13535801e9d7b721e6b
(6) 47f91679f06a83a8194b0cea5d4dda23c76a5ac6d3c787e739b0266eeb8d1e8e
(7) 343ef0dab83e600c19f8cec58f678b46252c411f86a065a5025c45a1e4cecf66
(8) 5c93f84dfd591b93b7dd1c24bf12bc4cc0b61e27260aad9e5804dba3b255f5f0
(9) e73b98737253e44bd0cd264b679ce88edba7b43ce20b3223a74c9d80129e0085

HD Wallet
==================
Mnemonic:      fog creek tuition tribe plastic head always convince monster gossip latin unfair
Base HD Path:  m/44'/60'/0'/0/{account_index}

Gas Price
==================
1

Listening on localhost:8545
```

其中给出了10个帐号的地址和私钥供我们使用。

为了后续的测试方便，我推荐在package.json 文件的script 项中添加如下内容：

```json
"test": "NODE_PORT=23456 nodemon src/app.js --exec babel-node & NODE_PORT=23457 nodemon src/app.js --exec babel-node"
```

这样，之后我们就可以（在另一个终端窗口中）通过输入：

```$ npm test```

一次性启动两个node进程分别监听23456和23457端口进行实验。

打开你惯用的http客户端，我用的是postman。先创建一个登录的POST请求http://localhost:23456/api/login， 请求体如下：

```json
{
	"privateKey": "fb7e95aa6f9b1333d6378001bed9956afb16ec6f36e111c32023f5fd8e8a7121"
}
```

这里的privateKey项应填写testrpc中给出的地一个私钥。响应应该是一个0x开头的十六进制数字，表示的是这个私钥对应帐号的地址。可以对比一下与testrpc中显示的结果是否相同。

![login1](../images/part2/login1.png "login1")

相似的，我们仅仅把目标端口号修改为23457，请求体中的私钥改为testrpc中的第二个私钥，重复此操作。

![login2](../images/part2/login2.png "login2")

之后我们用地一个帐号来部署智能合约，发送GET请求http://localhost:23456/api/deploy，得到的也是0x开头的十六进制数字，不过这个数字是协议部署的地址而非某个帐号的地址。

![deploy](../images/part2/deploy.png "deploy")

我们还需要让第二个帐号与只能合约建立连接，发送POST请求http://localhost:23457/api/connect：

```json
{
	"address":"0x5707001F4Bb2A2b18f0487A63D64F30E82bE93eA"
}
```

address 项是我们刚刚得到的合约地址。一切正常将得到响应：

![connect](../images/part2/connect.png "connect")

之后我们从第一个帐号分别向第一个和第二个帐号写几条消息，发送POST请求http://localhost:23456/api/write：

```json
{
	"address":"0x87d33e486eb9773f905662cd05e7bbe85d0d1b28",
	"content":"Message to user using port 23456. N.O. 1"
}
```

类似地，可以修改address为第二个帐号的地址并向第二个帐号发送消息。

![write](../images/part2/write.png "write")

我向个帐号分别写了三条消息。现在我们尝试让第二个帐号读取写给自己的消息，发送POST请求http://localhost:23457/api/read：

```json
{
	"address":"0x139afc8e6a830eab4032952e0868d8df15372486"
}
```

得到结果如下：

![read_decrypt_success](../images/part2/read_decrypt_success.png "read and decrypted successfully")

再试试读取“不该读”的内容（发往第一个帐号的消息）：

![read_decrypt_fail](../images/part2/read_decrypt_fail.png "read but failed to decrypt")

大功告成！有兴趣的读者还可以观察一下每一步操作后打开testrpc的终端中的输出。

第二期的内容就到这里，对我的项目进度感兴趣的读者可以看看[这里](https://github.com/congxinUSC/Web3Study/)。之后我们还会增加新功能，例如对信息进行签名、智能协议之间通信、智能协议“主动调用”用户方的函数等。也会编写一个简单的前端来代替现在的http客户端与服务器交互。