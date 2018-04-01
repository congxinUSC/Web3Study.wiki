## 自己动手开发DApp（去中心化应用）其一
### 写在前面
之前在《[回归基础：从一个Node.js服务器实例开始](https://zhuanlan.zhihu.com/p/33776827)》中提到，我有意写一篇关于开发DApp（没有找到更严格的解释，上次文章中的链接实际上指向的是智能合约/协议，与DApp有一定的区别）的文章。本文中不会对更早发的《区块链真的值得关注吗？》和上问中提到的文章中涉及的概念、专有名词等重复进行解释。废话不多说，让我们进入正题。

### 什么是DApp？
想必大家已经对App，也就是Application/应用很熟悉了。DApp也没什么神秘的，只不过去中心化（Decentralized）的应用。去中心化体现在哪里呢？我们先来想想普通的App中心化在哪里。这里我们姑且不讨论那些运行过程可以完全脱离网络环境的离线App以及局域网内通信的App，就拿比较常见的社交软件来举例，我们姑且称其为“x聊”。

用户A和用户B从应用商店下载了x聊App的客户端，他们打开好友搜索界面，根据id等信息找到了对方，然后开始互相发送信息。这一系列的过程中，实际上A和B之间的通信都并非直接传达至彼此的，而是需要经过一个第三方，也就是服务器S。如果对为什么要使用这种结构而非直接让用户之间通信抱有疑问，可以思考一下如果用户数量很多，他们之间应该用什么方式通信。你会发现采用这种中心化的服务器-客户端结构是目前最为简单可行的解决方案。

![借助第三方的通信](../images/part1/chatApp.jpg "借助第三方的通信")

这样的结构有什么弊端呢？主要问题在于这一系统的运作依赖一个可信的，稳定的服务器方。实践证明这通常来讲不是个大问题，但是如果服务器方受到攻击或是“出卖”了客户端方呢？有没有什么方法能够排除这种不稳定因素呢？

最近较为流行的区块链提供了一个可能的解决方案。

回到DApp的解释，去中心化应用中的去中心化，实际上就是在用区块链上运行的智能合约替代传统服务器应用，客户端没有本质的变化。

### 于是我们要写什么？
先说结论：一个Node.js服务器和若干个客户端，本文中只涉及服务器方面。我知道你们肯定在想：“不是刚说不要服务器的吗？”先别急，听我解释。前文提到传统的服务器-客户端模式的问题在于天然地要求客户端方信任单一的服务器方。而如果每个用户都拥有属于自己的服务器就避免了这一问题。我们最终DApp最终的结构大致可以表示为：智能合约（共享）-服务器（以用户为单位）-客户端（以设备为单位）。那么为什么不直接使用客户端去与智能合约交互呢？

原因有很多，这里只提两个比较重要的。第一个是DApp无论如何都需要与智能合约交互，而智能合约是运行在区块链上的。那么紧接着一个问题来了，区块链本地运行的终端在哪里呢？理论上来讲的确可以是任何设备，但是由于区块链运行的很多操作都计算和存储开销较大，这就导致了轻便的移动设备不是很适合作为终端的运行载体。这就限制了DApp在移动端，例如智能手机上的运行。解决方案就是用户拥有一台性能较好的设备，向上连接区块链，向下对自己的各个设备提供服务。第二个问题在于密钥管理。基于区块链的应用基本上都需要用户保管私钥进行身份的验证。同一个用户在不同终端输入和存储同一份密钥无疑会提高密钥泄漏的风险。

至于为什么我选择了用Node.js来写服务器，完全是因为以太坊（[Ethereum](https://www.ethereum.org/)）提供的残缺不全的API中供JavaScript使用的[Web3.js(1.0 beta)](https://web3js.readthedocs.io/en/1.0/)是相对来讲最完整的。顺带一提我自己并不擅长JavaScript而且不是很喜欢ES5以前的语法。

就本文的篇幅之内，我们将会完成一个实现与智能合约和模拟客户端进行基本交互的Node.js服务器。

### 正式开工！
提醒：以下内容需要读者对Node.js有一些基本的了解并完成node的安装。完全零基础的读者可以参考《[回归基础：从一个Node.js服务器实例开始](https://zhuanlan.zhihu.com/p/33776827)》后再回到这里。由于在这篇文章中样例的代码量较少我没有放出源码，这里从头建立工程。

第一步：配置环境，创建项目

在合适的位置新建文件夹作为工程的根目录，在终端中移动至该目录下并输入：

```$ npm init```

几轮问答（可以全部回车选择默认选项）后工程初始化完成，之后下载依赖包和开发依赖包：

```
$ npm i -S express body-parser web3 solc cryptico
$ npm i -D babel-cli babel-loader babel-preset-env babel-preset-stage-2 webpack
```

其中大部分包在之前的文章中解释过，而且也非常常用。web3就是前文提到的以太坊提供的API，里面包含了JavaScript与智能协议交互所需的绝大部分功能。solc是Solidity Compiler的简称。负责编译智能协议。Solidity是目前在以太坊平台上编写智能合约的语言中文档支持较为全面的一个。读者暂时不需要对语法太担心，一是它的语法与常用的c++、Python、JavaScript都有相似之处，不是很难理解，二是我们在本篇中不会写太复杂的智能协议。cryptico是一个简易的密码学库。

还有两个全局的依赖项（全局只是为了在命令行中使用方便）：

```
$ npm install -g ethereum-testrpc
$ npm install -g nodemon
```

其中[nodemon](https://nodemon.io/)的作用是监视源文件的改动，让我们不必每次修改源文件之后都手动重启服务。ethereum-testrpc则是用于提供一个模拟的区块链客户端，让我们不用在开发和测试过程中动用真金白银外加等待挖矿。

最后别忘了写babel的配置文件，创建.babelrc（别忘了.），写入：

```json
{
  "presets": ["env","stage-2"],
  "plugins": []
}
```

好的，基础配置完成。

第二步：编写智能合约

源文件按类型要分为两个部分，一个是我们的服务器代码.js文件，另一个是智能合约的.sol文件。我们先写智能合约。官方推荐的IDE是基于网页浏览器的[remix](https://remix.ethereum.org/)。默认情况下，打开这个IDE会看到教程中的一个用来投票的范例。我们建立一个新的myContract.sol，并输入：

```solidity
pragma solidity ^0.4.19;
// the contract definition is like a class definition in c++
contract myContract {

}
```

（知乎不提供solidity代码的语法高亮，用JavaScript的先凑合着）第一句话会在之后编译只能协议的时候告诉编译器如何处理该文件，需要注意的一点是，高版本可能能支持一些较新的特性，但是solc并不一定支持。笔者创建工程时solc支持的最高版本是0.4.19。

contract表示之后定义一个合约，合约和面向对象程序设计中的类非常相似，在本篇的范围内我们甚至可以就把它当成一个类。

之后让我们往里面填充点内容：

```solidity
contract myContract {

    // just some simple value in the storage, by default they are private
    string message;

    // like classes smart contract has a constructor, this is called when an instance of the contract is deployed
    function myContract() public {
        message = "Hi!";
    }
}
```

我们定义了一个字符串型的存储变量，它基本上等同于类的成员变量。之后定义了一个与合约同名的共有函数，和你们想的一样，这是合约的构造函数。它会在合约被部署到区块链上（也就是实例化）的时候被调用，进行一些初始化操作。继续添加内容：

```solidity
contract myContract {
    // this is a constant function, which means it doesn't change the state of the contract.
    // constant function call doesn't need any synchronization so no mining process is needed for it.
    function myRead() public constant returns(string) {
        return message;
    }

    // this function changes the state of the contract, note that if you want to return something from it, use events
    function myWrite(string _message) public {
        message = _message;
    }
}
```

又添加了两个公有的成员函数。先看看myRead()，这个函数除了与构造函数相同的部分外，还带上了constant和returns关键字。顾名思义，constant代表这个函数不修改合约的内容（存储的变量），而returns声明了它返回的类型。函数体内的返回值类型要与这个类型匹配。myWrite()有一个参数，这没什么新鲜的，要注意到它不是constant函数（即修改了合约中的变量），我们之后会在调用这两个函数的时候看出有无constant关键字的区别非常显著。

不出意外，上文中的代码应该能够顺利编译，在remix中确认代码中没有错误后，我们就可以把它保存下来进行下一步了。

第三步：编写Node.js服务

index.js文件（别的名字注意修改package.json文件中的对应项）。首先是引用包：

```ecmascript 6
import express from 'express';
import Web3 from 'web3';
import fs from 'fs';
import solc from 'solc';
import bodyParser from 'body-parser';
```

与本地的testrpc（虚拟区块链客户端）建立连接并创建web3对象：

```ecmascript 6
// we use testrpc as our provider
let provider = new Web3.providers.HttpProvider("http://localhost:8545");
let web3 = new Web3(provider);
```

读取、编译智能合约并为之后创建合约对象做好准备：

```ecmascript 6
// read the contract source code from file or whatever
let contractCode = fs.readFileSync('src/myContract.sol').toString();
let compiledContractCode = solc.compile(contractCode);

let abiDefinition = JSON.parse(compiledContractCode.contracts[':myContract'].interface);
let byteCode = compiledContractCode.contracts[':myContract'].bytecode;
```

这里的abiDefinition可以理解为对于智能合约接口的描述，它让我们（在JavaScript中）知道合约有哪些函数哪些变量。byteCode则是会在区块链中运行的字节码，相当与在windows系统下运行的exe文件。

一些之后会用到的变量声明和初始化：

```ecmascript 6
let accountAddress = null;
let myContract = null;
let contractInstance = null;
```

创建提供服务的express对象、路由并且启用请求体解析的功能：

```ecmascript 6
// set up an express server
let app = express();
let api = express.Router();

// use body-parser to get the request body
app.use(bodyParser.json());
```

让我们先把骨架搭好，暂时跳过具体的请求处理部分：

```ecmascript 6
app.use('/api', api);

let server = app.listen(process.env.NODE_PORT, () => {
  let host = server.address().address;
  let port = server.address().port;
  console.log('Node listening at http://%s:%s', host, port);
});
```

停下来思考一下，我们要与智能合约交互的话需要哪些操作呢？首先用户要有一个登录的操作，即用私钥解锁自己的帐号，之后的操作应当是一这个帐号的身份进行的。像这样：

```ecmascript 6
// this process is simulating logging in an account with the private key, later on it will contain code that unlocks the account
api.post('/login', (req, res) => {
  let privateKey = '0x' + req.body['privateKey'];
  accountAddress = web3.eth.accounts.privateKeyToAccount(privateKey).address;
  res.send(accountAddress);
});
```

细心的读者可能会注意到这里只是根据收到的私钥获取了对应的帐号（地址），并没有什么解锁的操作。这其实是因为使用testrpc的时候为了方便测试，默认情况下帐号都是设置为已解锁的。解锁本身只是调用一个api而已，这里为了之后的测试方便就暂时不加上了。

用户登录了，但是智能合约还没有上线（部署到区块链上）有什么用呢？所以我们需要部署合约的功能：

```ecmascript 6
// deploy a smart contract into the blockchain and get it's address
api.get('/deploy', (req,res) => {
  myContract = new web3.eth.Contract(abiDefinition);
  myContract.deploy(({data: byteCode, arguments:[]})).send({
    from: accountAddress,
    gas: '1500000'
  }).on('error', (err) => {
    console.log(err);
    res.send('error!');
  }).then((instance) => {
    contractInstance = instance;
    contractInstance.setProvider(provider);
    console.log(contractInstance);
    console.log(contractInstance.options.address);
    res.send(contractInstance.options.address);
  });
});
```

这里有一些内容可能会让人比较困惑（话说这个迷之配色是怎么回事）。myContract是一个合约对象，我个人给出的解释是它是一个用来描述要被部署到区块链上的合约的对象。调用其成员函数deploy之后，在回调函数中得到的instance才是合约被部署后用于和这个合约的实例交互的对象。deploy的参数是一个对象，其中data部分是我们之前获得的字节码，而arguments是一个数组，数组的内容是合约构造函数的参数。后面进跟着的send是什么我们之后在myWrite中再说。另外有人可能会注意到我在获得合约实例后又设置了一遍provider（连向的区块链客户端）。这是因为我写这部分代码的时候web3.js中有BUG，部署后provider会变成空，作者明确在github上面回复会在之后的更新中修复这一点。（BTW这个BUG真的是坑死我了，说多了都是泪）。

除了部署合约实例外，多个用户共用同一个实例的情况也很常见，所以我们还需要一个连接目标合约的功能。连接的时候要用到实例部署后得知的地址（contractInstance.options.address）：

```ecmascript 6
// connect to an existing smart contract instance
api.post('/connect', (req,res) => {
  let contractAddress = req.body['address'];
  contractInstance = new web3.eth.Contract(abiDefinition, contractAddress);
  res.send('ok!');
});
```

这里没有什么好解释的，我们看看如何调用合约的函数，先是比较简单的调用constant函数：

```ecmascript 6
// read some content from the smart contract storage
api.get('/read', (req, res) => {
  // use 'call' for constant functions
  contractInstance.methods.myRead().call(
  ).then((record) => {
    res.send(record);
  });
});
```

调用合约函数的通用方法是<合约对象>.methods.<函数名>(<参数列表>).call(...).<返回值和异常处理>。前后都比较好理解，call函数是实际发起函数调用的部分，它有可选的参数可以指定调用的时候“付费”的地址和价格信息。

Wait!付什么？为啥我跑个代码还要付费？对这个有疑问的读者可以看看我更早写的《[区块链真的值得关注吗？](https://zhuanlan.zhihu.com/p/33619050)》。简单来说就是在区块链上运行的更改区块链状态的代码要付给维护区块链运行的矿工们维护费（被成为"gas"）。但是由于call是用于对常函数（不改变协议状态的函数）调用的，所有运算和数据传输发生在本地，通常来讲并不需要付费。那么如果不是常函数呢？

```ecmascript 6
// write some content into the smart contract storage
api.post('/write', (req, res) => {
  let content = req.body['content'];
  // let target = req.body['address'];

  // use 'send' for non constant functions
  contractInstance.methods.myWrite(content).send({
    from: accountAddress,
    gas: '1500000'
  }).on('transactionHash', (hash) => {
    console.log('hash: ' + hash);
  }).on('confirmation', (confirmationNumber, receipt) => {
    console.log('confirmationNumber: ' + confirmationNumber);
    console.log('receipt: ' + receipt);
    res.json(receipt.events);
  }).on('error', console.error);
});
```

可以看到，和调用myRead()的时候不同，调用myWrite()的时候格式为<合约对象>.methods.<函数名>(<参数列表>).send(...).<返回值和异常处理>。

说实话，我当时看到这个send的时候是泰勒展开懵逼的。即使阅读了大量的文档，到这里还是很疑惑我调用个函数在这里send个啥，参数选项里面为什么是from、gas和gasPrise，to在哪里呢？种种疑惑让我几乎没法继续学习下去。后来才发现道理其实很简单……只是文档的说法对于我这种小白来说太迷了。用土话说就是，要想跑代码，留下买电（算力）财。from指的是从哪个账户出（当然是你自己的或者别人授权给你的账户），gas指的是你最多愿意用多少单位的gas跑这段代码（放心多余的会退给你的），gasPrise是油价，用于换算gas和以太币。至于to是谁，当然是矿工啦，你在写这里的时候是不知道谁会挖走这块矿，所以当然也就不用写to参数了。

至此，我们的一个简易DApp的后端部分就完成了。剩下的部分将会在下一篇文章中放出来。

完整代码和测试部分见[这里](https://github.com/congxinUSC/Web3Study/tree/version0.0)。

注意与本文对应的branch是version0.0。