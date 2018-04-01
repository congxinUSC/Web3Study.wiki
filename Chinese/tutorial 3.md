## 自己动手开发DApp（去中心化应用）其三

### 书接上文
本期推出的时间和上期的间隔大大超出了我的预期。而且这还是在上期文章推出的时候就已经基本完成了本期代码部分的编写和测试的前提下。此外由于原本规划的是一个短间隔的小更新，这次的内容量并不大。原本想再添加一些内容后放出来但是本周仍然忙碌。在这里为等待许久的读者们（如果有的话）道个歉，并且承诺下一期会在2018年4月2日之前放出，以表诚意。

上期《[自己动手开发DApp（去中心化应用）其二](https://zhuanlan.zhihu.com/p/34095764)》为中，我们为这个小小的DApp添加了一些安全性方面的功能，即对存储数据进行加密。本期中，我们将具体化它的应用场景并给出相应的需求，然后将其实现。我们假设这个DApp并非用于聊天，而是用来存储、管理和发送医疗记录的平台。既然如此，我们就需要对DApp中用户操作的类型进行一定程度的修改。

### 如何修改？

我们参照现实生活中的病例，简化模型，不妨做如下规定：

    1. 用户有两种互不冲突的角色（身份）：患者和医生。所有的用户都拥有患者身份，部分用户拥有医生身份。
    2. 用户总是可以读取自己的记录并且可以授权医生读取和追加自己的记录。
    3. 只有医生可以在得到追加记录的授权，并且医生只能在拥有授权的情况下追加患者记录。

实际的访问控制当然会比这个要复杂，不过我们在这里主要是展示如何加上这样的规则，并且之后也会简单地聊聊区块链是如何保障这些规则的正确实施的。至于为什么我选择了医疗记录这种目标场景，算是我个人的一点私心。我在《[区块链真的值得关注吗？](https://zhuanlan.zhihu.com/p/33619050)》中提到的未能完成的hackathon项目就是使用区块链搭建医疗记录平台。现在找个机会完成它也算是给之前辜负的队友一个交代。

### 正式开工！
照例先修改智能合约部分的代码。从简单的开始修改，我们知道很多高级语言，例如c/c++中都拥有结构体或相似的概念让人们可以更好地将数据组织起来，solidity中同样拥有结构体（struct）。回顾一下前两期中的智能合约部分，用户的RSA公钥和记录索引列表是被分别作为两个共用相同键的映射（mapping）的值存储的。而这两者，外加本期中要引入的用户角色信息，都是与一个单一的用户绑定的。因此很容易想到将它们整合到一个“用户”数据结构中，然后创建一个从地址到用户结构的映射，就像这样：

```solidity
...
    struct User {
        string RSApubKey;
        uint[] recordIndices;
        uint8 role; // bitset, 1 as patient, 10 as doctor, 11 as both
    }

    mapping(address => User) userList;
...
```

这里用户角色我们用一个一字节大小的整型数表示，最低位为 1 表示该用户是患者，第二低位为 1 表示该用户是医生。

上一期中提到，区块链上的所有信息都是可以被所有人访问到的，那么对读权限的访问控制实际上只能通过密码学手段实现：即不拦着任何人查看内容的密文，但是只有拥有真正读权限的用户才能解密。之后我们需要想办法表示某个医生对某个患者是否有写权限。不考虑效率问题，比较直观的一个解决方案是建立一个逻辑上的二维布尔值数组，如果第 i 行第 j 列的值为 true 则表示第i个医生对第j个患者具有写入权限。

考虑实现，在solidity中目前还不支持二维动态数组，另外用户本身已经有地址作为唯一标识符，因此使用两层的映射表示这个写权限表较为合理：

```solidity
...
    mapping(address => mapping(address => bool)) rights;// patient -> doctor
...
```

这里我规定外层键为患者地址，内层键为医生地址。实际上保证统一即可。

我们还需要一个用户注册的功能，注册时应当在 userList 中添加一个 User 类型的对象，设置其 RSA 公钥并赋予其患者角色，可以修改之前设置公钥的函数 setPubKey 为：

```solidity
...
    function registerWithKey(string _pubKey) public {
        userList[msg.sender].RSApubKey = _pubKey;
        userList[msg.sender].role |= 1;
    }
...
```

别忘了更新构造函数：

```solidity
...
    // like classes smart contract has a constructor, this is called when an instance of the contract is deployed
    function myContract(string _pubKey) public {
        // initializing code
        recordCount = 0;
        registerWithKey(_pubKey);
    }
...

```

光有患者没有医生怎么行呢？我们还需要让用户成为医生的渠道：

```solidity
...
    function becomeDoctor() public {
        userList[msg.sender].role |= 2;
    }
...
```

在本期中我们暂时不考虑为用户成为医生设置什么样的条件，本系列后续的文章中会在展示智能合约之间互动的时候模拟“医生资质审查”的过程。

之后是最重要的两个函数，患者对医生授予写入自己记录的权限和医生为患者写入新的记录。二者实现如下：

```solidity
...
    event opDone(bool indexed _isSet);

    function assignConsulation(address _doctor) public {
        if((userList[_doctor].role | 0xFD) != 0xFF) {
            opDone(false);
            return;
        }
        rights[msg.sender][_doctor] = true;
        opDone(true);
    }

    // this function changes the state of the contract, note that if you want to return something from it, use events
    function setRecord(address _target, string _record) public {
        if(!rights[_target][msg.sender]) {
            opDone(false);
            return;
        }
        User storage _usr = userList[_target];
        _usr.recordIndices.push(recordCount);
        records[recordCount] = _record;
        recordCount++;
        rights[_target][msg.sender] = false;
        opDone(true);
    }
...
```

说重要实际上实现起来也没有什么难度。首先我们定义了一个事件 opDone 来表示这两种操作是否成功进行（上期的 newRecord 事件也用不上了，删掉吧）。

对于授权操作，智能合约会检查被授权用户是否拥有医生资格。若是，则将写权限表中的对应项置为 true 并返回成功，否则直接返回失败。

对于写入记录操作，我们首先查询写权限表，如果操作者没有写入权限，则直接返回失败。否则进行和之前的写入操作类似的工作，需要修改三点。一是用户的记录索引列表现在被封装在 User 类型的结构体中，访问方式有轻微的变动。二是发送的事件（即返回值）改为 true。三是在写入完成之后，重新将写入权限恢复。这是因为我们希望一个用户对一个医生的授权只生效一次而不是直到用户主动取消为止授权一直有效。

这里可能有人会问：“每一个客户端上都在运行着一份智能合约实例的拷贝，而且用户对自己的那份合约拥有完全的控制，怎么防止用户篡改合约内容以达到非法写入的目的呢？”不要忘记，整个智能合约乃至其运行环境的虚拟机状态都是被存储在区块链上的内容。而单一个体尝试将内容（即新的虚拟机状态）写入区块链是要拥有大量的算力和好运气的。客户需要联合若干个其他的矿工挖出自己篡改合约后对应的块。这本身就已经十分困难，因为根据区块链的性质客户联合的这些矿工累计起来需要有整个网络中很大比重的算力才比较有可能实现这一点，而且还得看运气。当然这里说算力是默认DApp运行在基于工作量证明的区块链上，因为以太坊平台截止至目前为止还是这种模式。如果区块链本身采用其它形式的共识机制，则需要将算力替换为其它资源（例如股权）。

总而言之，对于DApp的开发者而言，完全可以无视这些，把区块链当作一个没有独立个体拥有、没人能篡改它运行状态的服务器来看待。

接下来修改 express 服务器部分。

这部分主要是为两个新的功能提供接口。首先是用户注册为医生的接口：

```ecmascript 6
api.get('/becomeDoctor', (req, res) => {
  contractInstance.methods.becomeDoctor().send({
      from: accountAddress,
      gas: '1500000'
    }
  ).on('transactionHash', (hash) => {
    // console.log('hash: ' + hash);
  }).on('confirmation', (confirmationNumber, receipt) => {
    // console.log('confirmationNumber: ' + confirmationNumber);
    // console.log('receipt: ' + receipt);
    res.json(receipt.events);
  }).on('error', (error) => {
    console.log(error);
    res.send('error!');
  });
});
```

没有太多需要解释的内容，一切正常的话应该什么都不会返回，我们这里为之后可能的返回操作结果预留了空间。

之后是用户授权医生写入记录的接口，我们称其为“会诊”：

```ecmascript 6
api.post('/consult', (req, res) => {
  let target = req.body['address'];

  contractInstance.methods.assignConsulation(target).send({
    from: accountAddress,
    gas: '1500000'
  }).on('transactionHash', (hash) => {
    // console.log('hash: ' + hash);
  }).on('confirmation', (confirmationNumber, receipt) => {
    // console.log('confirmationNumber: ' + confirmationNumber);
    // console.log('receipt: ' + receipt);
    res.json(receipt.events);
  }).on('error', (error) => {
    console.log(error);
    res.send('error!');
  });
});
```

如果授权成功（即目标是合法的医生）则会返回操作成功，否则会返回失败。

除此之外我还对读取记录的函数进行了少许修改，从恒定读取目标用户所有的记录改为了读取最新的指定数目条记录。由于这一功能与开发的核心内容关联不大而且较为简单，这里不占用篇幅列出和解释。有兴趣的读者可以自己实现一下，当然我在文末仍然会贴出项目在github上的链接供读者参考或比对。

接下来是测试部分。

和之前一样，我们先启动testrpc、在两个不同的端口开启node服务器，分别模拟两个用户登录，用一个用户部署智能合约另一个连接至该合约。然后是不同的部分。

我们首先尝试下在没有授权的情况下从端口号为23456的用户给23457用户写入记录，如同预料，返回的event中显示写入失败：

![reject](../images/part3/reject.png "reject")

这里有一点看着比较奇怪的地方就是返回值中的 _isSet 项并非想象中的 false 而是 null 。这个我个人认为是当前版本 web3.js API 不能正确区分不同种类的零值的一个 bug 。目前没有找到确切的证据证明这一点，但是我有两个侧面的依据让我认为这一猜想正确的可能性较大。一是整数 0 在返回值中也显示是 null ，二是 solidity 中支持枚举类型，但是返回枚举类型时仍然会以整数值的形式给出，而这一点是官方文档中给出明确声明的。另外还有一个与 web3.js 没有直接关联的证据是 JavaScript 自身的零值设置本身就非常混乱。

不管怎么说，应该尝试读取一下23457用户的记录来进一步验证写入被拒绝：

![proof_of_write_rejection](../images/part3/proof_of_write_rejection.png "proof of write rejection")

然后我们尝试在23456用户没有成为医生的前提下让23457用户给23456用户授权修改自己的记录，仍然操作失败：

![fail_consult](../images/part3/fail_consult.png "fail to consult")

现在让23456用户成为医生：

![become_doctor](../images/part3/become_doctor.png "become doctor")

此时再进行授权操作，应当成功：

![success_consult](../images/part3/success_consult.png "consult success")

作为被授权医生的23456用户再尝试写入操作：

![success_write](../images/part3/success_write.png "write success")

最后我们读取出来验证一下：

![read_one_record](../images/part3/read_one_record.png "read success")

实际上这个测试没有验证所有情况下程序的运行结果正确。我私下里是进行了完整的实验验证的，但是要全部贴在这里就非常冗长了，因此只挑几个重点的给出。读者可以在自己实现到这一步后加以验证。当然如果发现了我哪里写错了也欢迎指正！

本期到这里就要结束了，想要github链接的朋友戳[这里](https://github.com/congxinUSC/Web3Study/tree/master)（链接本身指向主分支，本期的内容对应version0.2分支）。

随着DApp内容的增多，本系列后续的文章中可能会跳过一些不重要代码的变动和解释。举个例子来说，细心的读者可能已经发现了本期提到了患者给医生授权新增记录但是没有给出患者给医生阅读过往记录的实现。这是因为这部分功能脱离了DApp开发的核心内容，只是具体应用相关的东西并且我相信读者完全有能力用现有的“积木”搭出这样的功能。这种情况下文章中不保证出现对相关代码的描述但是我工程的源码中会在当次或者下一次更新中实现对应的功能。