## 自己动手开发DApp（去中心化应用）其四

### 书接上文
险些跳票，文档的整理工作花费了不少时间，不过终究还是赶上4月2日的发布时间了。上期《[自己动手开发DApp（去中心化应用）其三](https://zhuanlan.zhihu.com/p/34884643)》中，我们为DApp设定了一个更加具体的应用场景即将其打造为一个医疗记录平台，用结构体（struct）重新组织了数据，此外还设置了写入权限控制。这一次我们将要引入修饰符完善权限控制的功能并且通过一个简单的例子介绍智能合约之间交互的方式。

### 正式开工！

**智能合约部分：**

在上一期中我们通过检查用户是否具有医生角色判断患者是否能够与该用户“会诊”即允许其写入自己的医疗记录。这里涉及两个函数：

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

它们有个共同的特点，那就是在函数最开始的部分判断后续的操作是否可行，如果不可行则返回错误并退出。在测试环境中这的确可以满足我们的需求但是它有个比较严重的缺陷：作为非常函数，它的调用是会产生开销的，即使这个调用实际上只是判断操作不合法并退出。这对于用户来说是十分不友好的。我们希望把判断合法性的部分与后续的实际操作分离开。除此之外，合法性判断部分的代码也与我们函数的主要功能没有太大的关联。从各种方面考虑都应该进行一些修改。

作为一个对设计模式了解较少的业余程序员，我一开始想到的解决方案实际上是外层套一个常函数，但是很快我发现使用这种方法会造成调用上的极大不便。所幸 solidity 提供了更好的解决方案：使用 modifier。modifier 允许我们使用装饰模式更改函数的功能。就我目前粗浅的理解，装饰模式（仅对函数装饰部分）是一个上述功能（即在一个函数外再套一层外套）的一个语法糖，让函数调用的地方不需要针对“换外套”进行修改。这非常符合我们目前的需求。据此我们进行如下修改：

```solidity
    modifier needAuthentication(address _target) {
        //require(rights[_target][msg.sender]);
        //_;
        if(rights[_target][msg.sender]) {
            _;
            emit opDone(true);
        } else {
            revert();
            emit opDone(false);
        }
    }

    modifier needDoctor(address _target) {
        //require((userList[_target].role | 0xFD) == 0xFF);
        //_;
        if((userList[_target].role | 0xFD) == 0xFF) {
            _;
            emit opDone(true);
        } else {
            revert();
            emit opDone(false);
        }
    }

    // this function changes the state of the contract, note that if you want to return something from it, use events
    function setRecord(address _target, string _record) public needAuthentication(_target) {
        User storage _usr = userList[_target];
        _usr.recordIndices.push(recordCount);
        records[recordCount] = _record;
        recordCount++;
        rights[_target][msg.sender] = false;
    }

    function becomeDoctor(address _agency) public {
        AuthorizingAgency _aa = AuthorizingAgency(_agency);
        if(_aa.isQualified(msg.sender)) {
            userList[msg.sender].role |= 2;
            emit opDone(true);
        } else {
            emit opDone(false);
        }
    }
```

改动分为两个方面：定义modifier和修改原函数。先看modifier的定义。modifier需要一个名字以便之后在函数定义中使用，它和函数一样可以接收参数并且有自己的“函数体”。可以看到我将原本在函数顶部的合法性检查以及运行之后的消息发送放到了modifier的“函数体”中。

注意“_”符号，它表示运行modifier修饰的函数。revert() 是solidity的内建函数，功能是回滚操作并且退款。

如果读者直接去solidity的官方教程上查询案例，多半会先看到我注释掉的实现方式。其中require() 函数的功能可以看作 if(!<条件>) { revert(); return; } 很多情况下使用这种方式更加合理一些，这里没有使用的主要原因是我以为这种方式让我无法在不满足调用条件的情况下发送消息告知调用者调用失败（因此需要用其他方式进行处理）。后发现失败的处理方式该改的还是要改，但是包含在了之前写的错误处理中。对于上述提到的内建函数更详细的介绍参考[这篇文章](https://media.consensys.net/when-to-use-revert-assert-and-require-in-solidity-61fb2c0e5a57)。

除此之外，emit 表示发送消息，之前的代码中直接使用 opDone(true); 的方式虽然也是正确的但是已经属于不被推荐的语法。

现在我们的智能合约要求患者只能找医生为自己看病，但是却对成为医生没有加入任何的限制。解决方案可以是将医生资质的审查逻辑也写入智能合约但是这个方式明显将不同的业务以过高的耦合度揉在了一起。当然我们也可以直接在智能合约里面查询一个权威机构的数据库来判断医生资质。这或许是短期内看最可行有效的解决方案，但是想想我们使用区块链的初衷，有没有办法让另一个智能合约来充当这个“权威机构”呢。答案是肯定的，智能合约之间是可以相互调用的，一个智能合约甚至可以派生和部署新的智能合约。

我们这里不讨论这个“权威机构”内部是什么样的逻辑，应该怎么判断医生资质，仅仅实现另一个非常简单的智能合约并完成一个合约对另一个合约的调用。

新建文件AuthorizingAgency.sol，写入如下内容：

```solidity
pragma solidity ^0.4.21;

contract AuthorizingAgency {

    function isQualified(address _applicant) external pure returns(bool) {
        return int(_applicant) % 2 == 0;
    }

}
```

里面只有一个函数根据申请者地址的奇偶性判断是否具有成为医生的资格（要是现实世界中医生资质是这么判断的恐怕是要天下大乱了，领会精神）。external表示这个函数只能从合约外部调用（实际上硬要说的话可以通过this.<函数名>的方式调用external函数但是这就失去意义了）。pure表示这个函数不仅不修改协议状态（如同constant或view，现在根据官方的推荐使用功能上等价的view替代constant），而且连读都不读协议的状态。实际功能方面这个设置显然不太合理，这里仅仅是借个地方介绍下solidity中更多的内容。

除了定义这个新的智能合约外，我们对原有的合约所在的文件进行修改，根据功能我已将其重命名为MedRecord.sol。

首先，协议之间互相调用的情况下，调用着需要知道被调用者“长什么样”。这一点是通过对被调用协议的声明实现的，类似于c/c++中的函数声明。在MedRecord.sol末尾加入：

```solidity
contract AuthorizingAgency {

    function isQualified(address _applicant) external pure returns(bool);

}
```

然后我们修改becomeDoctor() 函数：

```solidity
    function becomeDoctor(address _agency) public {
        AuthorizingAgency _aa = AuthorizingAgency(_agency);
        if(_aa.isQualified(msg.sender)) {
            userList[msg.sender].role |= 2;
            emit opDone(true);
        } else {
            emit opDone(false);
        }
    }
```

与之前相比，这里多了一个参数，即目标授权机构的智能合约地址。我们可以从代码中看出智能合约的引用实际上就是地址类型的变量，二者可以相互转化。这里我为什么没有使用modifier来判断用户是否能够成为医生留给读者思考。

至此，智能合约的修改完成，接下来**是服务器端**：

实际上服务器端几乎不需要进行修改，这就体现出来了modifier的优点。对原有的app.js主要的修改只有一处：即将原来的becomeDoctor接口修改为接受一个address类型的变量作为参数，并对返回的事件进行处理：

```ecmascript 6
api.post('/becomeDoctor', (req, res) => {
  let agency = req.body['agency'];
  contractInstance.methods.becomeDoctor(agency).send({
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

当然别忘了针对智能合约名称和文件名的修改（我对目录结构进行了少许调整，具体情况见文末github链接）。

当然别忘了，AuthorizingAgency合约需要有人部署，我们新建另一个agencyDeployer.js来完成这个任务：

```ecmascript 6
import Web3 from 'web3';
import fs from 'fs';
import solc from 'solc';

// we use testrpc as our provider
let provider = new Web3.providers.HttpProvider("http://localhost:8545");
let web3 = new Web3(provider);

// read the contract source code from file or whatever
let contractCode = fs.readFileSync('contracts/AuthorizingAgency.sol').toString();
let compiledContractCode = solc.compile(contractCode);
// create the contract object
let abiDefinition = JSON.parse(compiledContractCode.contracts[':AuthorizingAgency'].interface);
let byteCode = compiledContractCode.contracts[':AuthorizingAgency'].bytecode;

web3.eth.getAccounts().then(accounts => {
  let accountAddress = accounts[0];

  let MedRecord = new web3.eth.Contract(abiDefinition);
  MedRecord.deploy(({data: byteCode, arguments: []})).send({
    from: accountAddress,
    gas: '1500000'
  }).on('error', (err) => {
    console.log(err);
  }).then((instance) => {
    // console.log(contractInstance); // too long, only log when needed
    console.log('Authorizing agency deployed at address:');
    console.log(instance.options.address);
  });
});
```

大功告成！读者进行测试的时候别忘了修改becomeDoctor的请求（GET -> POST）。最新的改动可以查看我的[github仓库](https://github.com/congxinUSC/Web3Study)，当前文本对应 branch version0.3。