# event事件
`Event` 事件是<kbd>EVM</kbd>上日志的抽象，具有两大特点：
1. `emit` 触发事件，可以直接过滤、订阅事件
2. 经济友好，通过 `Event` 存储数据，每次存储大概花销 `2000gas`
```solidity
event Transfer(address indexed from, address indexed to, uint256 value);
```
事件<kbd>Transfer</kbd>内部参数表示需要记录在链上的变量类型和参数名称
  - 通过 `indexed` 关键字，单独将事件参数作为一个 `topic` 进行存储和索引
  - 一个 `Event` 最多拥有三个 `indexed` 数据
  - 没有 `indexed` 关键字修饰的参数作为 `data` 变量存储在 `data` 域中，作为参数解析

Solidity Event 最多支持 3 个 indexed 参数，普通 Event 还有一个隐含的 topic0 用于存储 Event Signature。如果声明 anonymous，则没有 topic0，可以使用 4 个 indexed 参数。

```solidity
// Anonymous Event：最多 4 个 indexed
event AnonymousEvent(
    address indexed user,
    uint256 indexed amount,
    uint256 indexed timestamp,
    bytes32 indexed orderId
) anonymous;
```

Indexed 参数存储在 Topics 中，可以被 Ethereum RPC 使用 topics 过滤；非 Indexed 参数存储在 Log Data 中，只能在获取日志后解码。

Gas 方面，Indexed Topic 每个需要 375 Gas，而 Log Data 每 Byte 需要 8 Gas。因此对于静态参数，非 Indexed 通常更便宜。但对于动态参数，Indexed 只存 Hash，非 Indexed 存完整编码数据，成本需要根据实际数据长度比较。

## Indexed 参数与 Topics
EVM Log 最多包含 4 个 Topic。普通 Event 的布局如下：

| 字段 | 内容 |
| ---- | ---- |
| topic0 | Event Signature Hash |
| topic1 | 第一个 indexed 参数 |
| topic2 | 第二个 indexed 参数 |
| topic3 | 第三个 indexed 参数 |
| data | 所有非 indexed 参数 |

以 `Transfer` 为例：
```solidity
event Transfer(address indexed from, address indexed to, uint256 value);
```
对应关系：
- topic0：`Transfer(address,address,uint256)` 的 `keccak256`
- topic1：`from`
- topic2：`to`
- data：`value`

`AnonymousEvent` 没有 topic0 签名，4 个 indexed 参数依次占用 topic0 到 topic3。

值类型的 indexed 参数按 32 字节写入 Topic；`string`、`bytes`、数组等动态类型的 indexed 参数只写入 `keccak256` 哈希。

## Anonymous Event 解析示例
下面这个 `anonymous` 事件同时包含静态 indexed、动态 indexed 和非 indexed 动态参数：

```solidity
event tips(
    uint8 indexed,
    string indexed,
    string
) anonymous;
```

三个参数分别是：
1. 第一个参数：`uint8 indexed`
2. 第二个参数：`string indexed`
3. 第三个参数：`string`，非 indexed

`anonymous` 表示不记录事件签名 Hash。假设触发后得到如下 Log：

```json
"topics": [
  "0x0000000000000000000000000000000000000000000000000000000000000000",
  "0x1c8aff950685c2ed4bc3174f3472287b56d9517b9c948127319a09a7a36deac8"
]
```

```text
data:
0x0000000000000000000000000000000000000000000000000000000000000020
0000000000000000000000000000000000000000000000000000000000000005
68656c6c6f000000000000000000000000000000000000000000000000000000
```

### Topics
由于事件声明了 `anonymous`，所以没有 Topic0 事件签名。两个 indexed 参数对应关系如下：

| Topic  | 内容 | 对应参数 |
| ------ | ---- | -------- |
| Topic0 | `0x000...000` | 第一个 `uint8 indexed` |
| Topic1 | `0x1c8a...eac8` | 第二个 `string indexed` |

Topic0 是 32 字节的 ABI 编码值。参数类型是 `uint8`，可以直接还原为 `0`。

Topic1 是字符串 `"hello"` 的 Keccak-256 哈希，即 `keccak256(bytes("hello"))`，不是 `"hello"` 的 ASCII 编码。可以这样验证：

```solidity
bytes32 hash = keccak256(bytes("hello"));
// 0x1c8aff950685c2ed4bc3174f3472287b56d9517b9c948127319a09a7a36deac8
```

### Data
Data 保存第三个参数 `string` 的 ABI 编码，可以分成三个 32 bytes：

| 位置 | 值 | 含义 |
| ---- | -- | ---- |
| 第 1 个 32 bytes | `0x20` | 偏移量 32 bytes，动态字符串从 Data 起始位置后 32 bytes 开始 |
| 第 2 个 32 bytes | `0x05` | 字符串长度为 5 bytes |
| 第 3 个 32 bytes | `68656c6c6f` | 十六进制转 ASCII 得到 `hello` |

解码结果：
- 第一个参数：`0`
- 第二个参数：无法直接还原原字符串，但可以验证是否为 `hello`
- 第三个参数：`hello`

Data 里没有第二个字符串，是因为第二个参数声明了 `string indexed`。Solidity 对动态类型的 indexed 参数，会把 `keccak256` 哈希放入 Topic，原始内容不进入 Data。因此：
- `topics[1]`：`keccak256("hello")`
- `data`：第三个参数 `"hello"` 的 ABI 编码

### 用 ethers.js 解析
`anonymous` 事件建议通过合约 ABI 和事件定义解析：

```javascript
const iface = new ethers.Interface([
  "event tips(uint8 indexed, string indexed, string) anonymous"
]);

const parsed = iface.parseLog({
  topics: log.topics,
  data: log.data
});

console.log(parsed.args);
```

这里的 ABI 参数没有名称，可以通过索引访问：

```javascript
console.log(parsed.args[0]); // 0
console.log(parsed.args[1]); // indexed string 的哈希值
console.log(parsed.args[2]); // hello
```

第二个参数在 ethers 中通常会以 `Indexed` 对象表示，动态 indexed 参数的哈希可通过 `.hash` 获取，具体取决于 ethers 版本。

### 结论

| 参数 | 类型 | 存储位置 | 能否直接还原 |
| ---- | ---- | -------- | ------------ |
| 第一个 | `uint8 indexed` | Topic0 | 可以，得到 `0` |
| 第二个 | `string indexed` | Topic1 | 不可以，只能获得哈希 |
| 第三个 | `string` | Data | 可以，得到 `hello` |

`anonymous` 只取消事件签名哈希占用的 Topic0，indexed 动态参数仍然按哈希规则存储。这个事件一共使用两个 Topic，因为只有两个参数声明了 `indexed`。

## Indexed 与 Gas
`LOG` 指令的 Gas 计算为：

```text
Gas = 375 + 375 × topics + 8 × dataBytes
```

其中：
- `375`：Log 基础 Gas
- `375 × topics`：每个 Topic 的 Gas
- `8 × dataBytes`：每个 Data Byte 的 Gas

另外还会支付读取 Log 数据时的 memory expansion。

对于静态参数 `uint256`：

| 方式 | Gas 成本 |
| ---- | -------- |
| Indexed | 375 Gas |
| 非 Indexed | 256 Gas（32 × 8） |

这个例子里，不使用 Indexed 更便宜。动态类型则要把完整编码长度算进去，再和 Indexed 的 Hash 成本比较。

## Golang 解析 event事件
```golang
func ParseLogFromReceipet(contract, txhash string) {
    receipet, err := client.TransactionReceipt(context.Background(), common.HexToHash(txhash))
    if err != nil {
       log.Fatalf("Error in get TransactionReceipt: %s", err)
    }
    if receipet.Status == 0 {
       fmt.Printf("Tx has failed\n")
       return
    }
    logs := receipet.Logs
    ParseLogs(logs, contract)
}

func ParseLogs(logs []*types.Log, contract string) bool {
    for _, logData := range logs {
       if logData.Address != common.HexToAddress(contract) {
          continue
       }
       Sender := common.HexToAddress(logData.Topics[1].Hex())
       types, _ := strconv.ParseInt(hexutil.Encode(logData.Topics[2].Bytes())[2:], 16, 64)
       uuid, _ := strconv.ParseInt(hexutil.Encode(logData.Topics[3].Bytes())[2:], 16, 64)
       fmt.Printf("Contract: %s, Sender: %s, types: %d, uuid: %d\n", contract, Sender, types, uuid)
       return true
    }
    return false
}
```
## [event topic过滤](https://github.com/ethereum/go-ethereum/blob/master/interfaces.go#L181)
同时过滤topic1 + topic2 的 logs
```golang
for startBlockHeight < latestblockNum {
		toblock := startBlockHeight + 10000
		if toblock > latestblockNum {
			toblock = latestblockNum
		}
		query := ethereum.FilterQuery{
			FromBlock: big.NewInt(startBlockHeight),
			ToBlock:   big.NewInt(toblock),
			Addresses: []common.Address{common.HexToAddress(contract)},
			Topics:    [][]common.Hash{{common.HexToHash("topic1"), common.HexToHash("topic2")}},
		}
		logs, err := mainnetLPClient.FilterLogs(context.Background(), query)
		if err != nil {
			fmt.Printf("Error in filter logs: error:%v", err)
			return
		}
}
```
