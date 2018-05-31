Beside the official [DApp APIs](./JSON-RPC) interface webchaind
has support for additional management APIs. Similar to the DApp APIs, these are also provided using
[JSON-RPC](http://www.jsonrpc.org/specification) and follow exactly the same conventions. Webchaind comes
with a console client which has support for all additional APIs described here.

## Enabling the management APIs

To offer these APIs over the Webchaind RPC endpoints, please specify them with the `--${interface}api`
command line argument (where `${interface}` can be `rpc` for the HTTP endpoint, `ws` for the WebSocket
endpoint and `ipc` for the unix socket (Unix) or named pipe (Windows) endpoint).

For example: `webchaind --ipcapi admin,webchain,miner --rpcapi webchain,web3 --rpc`

* Enables the admin, official DApp and miner API over the IPC interface
* Enables the official DApp and web3 API over the HTTP interface

The HTTP RPC interface must be explicitly enabled using the `--rpc` flag.

Please note, offering an API over the HTTP (`rpc`) or WebSocket (`ws`) interfaces will give everyone
access to the APIs who can access this interface (DApps, browser tabs, etc). Be careful which APIs
you enable. By default Webchaind enables all APIs over the IPC (`ipc`) interface and only the `db`, `webchain`,`net` and `web3` APIs over the HTTP and WebSocket interfaces.

To determine which APIs an interface provides, the `modules` JSON-RPC method can be invoked. For
example over an `ipc` interface on unix systems:

```
echo '{"jsonrpc":"2.0","method":"modules","params":[],"id":1}' | nc -U $datadir/webchaind.ipc
```

will give all enabled modules including the version number:

```
{  
   "id":1,
   "jsonrpc":"2.0",
   "result":{  
      "admin":"1.0",
      "db":"1.0",
      "debug":"1.0",
      "eth":"1.0",
      "miner":"1.0",
      "net":"1.0",
      "personal":"1.0",
      "shh":"1.0",
      "txpool":"1.0",
      "web3":"1.0"
   }
}
```

## Consuming the management APIs

These additional APIs follow the same conventions as the official DApp APIs. Web3 can be
[extended](https://github.com/ethereumproject/web3.js/pull/229) and used to consume these additional APIs. 

The different functions are split into multiple smaller logically grouped APIs. Examples are given
for the [JavaScript console](./JavaScript-Console) but
can easily be converted to an RPC request.

**2 examples:**

* Console: `miner.start()`

* IPC: `echo '{"jsonrpc":"2.0","method":"miner_start","params":[],"id":1}' | nc -U $datadir/webchaind.ipc`

* HTTP: `curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[],"id":74}' localhost:39573`

With the number of THREADS as an arguments:

* Console: `miner.start(4)`

* IPC: `echo '{"jsonrpc":"2.0","method":"miner_start","params":[4],"id":1}' | nc -U $datadir/webchaind.ipc`

* HTTP: `curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[4],"id":74}' localhost:39573`

## List of management APIs

Beside the officially exposed DApp API namespaces (`webchain`, `shh`, `web3`), Webchaind provides the following
extra management API namespaces:

* `admin`: Webchaind node management
* `debug`: Webchaind node debugging
* `miner`: Miner management
* `personal`: Account management
* `txpool`: Transaction pool inspection

| [admin](#admin)              | [debug](#debug)                                   | [miner](#miner)                     | [personal](#personal)                     | [txpool](#txpool)          |
| :--------------------------- | :-----------------------------------------------  | :---------------------------------- | :--------------------------------------- | :------------------------- |
| [addPeer](#admin_addpeer)    | [backtraceAt](#debug_backtraceAt)                 | [makeDAG](#miner_makedag)         | [importRawKey](#personal_importrawkey)   | [content](#txpool_content) |
| [datadir](#datadir)          | [blockProfile](#debug_blockProfile)               | [setExtra](#miner_setextra)           | [listAccounts](#personal_listaccounts)   | [inspect](#txpool_inspect) |
| [nodeInfo](#admin_nodeinfo)  | [cpuProfile](#debug_cpuProfile)                   | [setGasPrice](#miner_setgasprice)         | [lockAccount](#personal_lockaccount)     | [status](#txpool_status)   |
| [peers](#admin_peers)        | [dumpBlock](#debug_dumpblock)                     | [start](#miner_start)   | [newAccount](#personal_newaccount)       |                            |
| [setSolc](#admin_setcolc)    | [gcStats](#debug_gcStats)                         | [startAutoDAG](#miner_startautodag)               | [unlockAccount](#personal_unlockaccount) |                            |
| [startRPC](#admin_startrpc)  | [getBlockRlp](#debug_getblockrlp)                 | [stop](#miner_stop) |  [sendTransaction](#personal_sendtransaction)                          |                                     |
| [startWS](#admin_startws)    | [goTrace](#debug_goTrace)                         | [stopAutoDAG](#miner_stopAutodag)                 |                                          |                            |
| [stopRPC](#admin_stoprpc)    | [memStats](#debug_memStats)                       |    |                                          |                            |
| [stopWS](#admin_stopws)      | [seedHash](#debug_seedhash)                       |                                     |                                          |                            |
|                              | [setBlockProfileRate](#debug_setBlockProfileRate) |                                     |                                          |                            |
|                              | [setHead](#debug_sethead)                         |                                     |                                          |                            |
|                              | [stacks](#debug_stacks)                           |                                     |                                          |                            |
|                              | [startCPUProfile](#debug_startCPUProfile)         |                                     |                                          |                            |
|                              | [startGoTrace](#debug_startGoTrace)               |                                     |                                          |                            |
|                              | [stopCPUProfile](#debug_stopCPUProfile)           |                                     |                                          |                            |
|                              | [stopGoTrace](#debug_stopGoTrace)                 |                                     |                                          |                            |
|                              | [traceBlock](#debug_traceblock)                   |                                     |                                          |                            |
|                              | [traceBlockByNumber](#debug_blockbynumber)        |                                     |                                          |                            |
|                              | [traceBlockByHash](#debug_blockbyhash)            |                                     |                                          |                            |
|                              | [traceBlockFromFile](#debug_traceblockfromfile)   |                                     |                                          |                            |
|                              | [traceTransaction](#debug_tracetransaction)       |                                     |                                          |                            |
|                              | [verbosity](#debug_verbosity)                     |                                     |                                          |                            |
|                              | [vmodule](#debug_vmodule)                         |                                     |                                          |                            |
|                              | [writeBlockProfile](#debug_writeBlockProfile)     |                                     |                                          |                            |
|                              | [writeMemProfile](#debug_writeMemProfile)         |                                     |                                          |                            |

## Admin

The `admin` API gives you access to several non-standard RPC methods, which will allow you to have
a fine grained control over your Webchaind instance, including but not limited to network peer and RPC
endpoint management.

### admin_addPeer

The `addPeer` administrative method requests adding a new remote node to the list of tracked static
nodes. The node will try to maintain connectivity to these nodes at all times, reconnecting every
once in a while if the remote connection goes down.

The method accepts a single argument, the enode
URL of the remote peer to start tracking and returns a `BOOL` indicating whether the peer was accepted
for tracking or some error occurred.

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| Go      | `admin.AddPeer(url string) (bool, error)`      |
| Console | `admin.addPeer(url)`                           |
| RPC     | `{"method": "admin_addPeer", "params": [url]}` |

#### Example

```javascript
> admin.addPeer("enode://a979fb575495b8d6db44f750317d0f4622bf4c2aa3365d6af7c284339968eef29b69ad0dce72a4d8db5ebb4968de0e3bec910127f134779fbcb0cb6d3331163c@52.16.188.185:30303")
true
```

### admin_datadir

The `datadir` administrative property can be queried for the absolute path the running Webchaind node
currently uses to store all its databases.

| Client  | Method invocation                 |
|:-------:|-----------------------------------|
| Go      | `admin.Datadir() (string, error`) |
| Console | `admin.datadir`                   |
| RPC     | `{"method": "admin_datadir"}`     |

#### Example

```javascript
> admin.datadir
"/home/karalabe/.webchain"
```

### admin_nodeInfo

The `nodeInfo` administrative property can be queried for all the information known about the running
Webchaind node at the networking granularity. These include general information about the node itself as a
participant of the  P2P
overlay protocol, as well as specialized information added by each of the running application protocols
(e.g. `webchain`, `les`, `shh`, `bzz`).

| Client  | Method invocation                         |
|:-------:|-------------------------------------------|
| Go      | `admin.NodeInfo() (*p2p.NodeInfo, error`) |
| Console | `admin.nodeInfo`                          |
| RPC     | `{"method": "admin_nodeInfo"}`            |

#### Example

```javascript
> admin.nodeInfo
{
  enode: "enode://24bf4e5d671141c93c7d139b1b9774bc6c8b41a69ceff60dbcd1463bca1ad47ed2dbd07cf08b3bcf1d3c9b357d6268bce3c426716daecf97b2d82d6a2c9722d3@[::]:31440",
  id: "24bf4e5d671141c93c7d139b1b9774bc6c8b41a69ceff60dbcd1463bca1ad47ed2dbd07cf08b3bcf1d3c9b357d6268bce3c426716daecf97b2d82d6a2c9722d3",
  ip: "::",
  listenAddr: "[::]:31440",
  name: "webchaind/v0.1.0/linux/go1.10rc2",
  ports: {
    discovery: 31440,
    listener: 31440
  },
  protocols: {
    web: {
      difficulty: 978825875552,
      genesis: "0x78e066e78f30695e6c4218db4af16a670085b58e592378e864b40156b87a4c19",
      head: "0xa8a51971b7aed4608ac28ee886add7810593892d9fa4c343523846d4aaf07966",
      network: 37129
    }
  }
}

```

### admin_peers

The `peers` administrative property can be queried for all the information known about the connected
remote nodes at the networking granularity. These include general information about the nodes themselves
as participants of the P2P overlay protocol, as well as specialized information added by each of the running application
protocols (e.g. `webchain`, `les`, `shh`, `bzz`).

| Client  | Method invocation                        |
|:-------:|------------------------------------------|
| Go      | `admin.Peers() ([]*p2p.PeerInfo, error`) |
| Console | `admin.peers`                            |
| RPC     | `{"method": "admin_peers"}`              |

#### Example

```javascript
> admin.peers
[{
    caps: ["web/62", "web/63"],
    id: "31459b0af6eb3c92323190527c1ef91e4d17976a0ba089619c4a6d1eba5bb17fafc939a906544a03e2eb3ca1f07249edd4905bfc6e3cf63cc31f7deeac6d7f65",
    name: "webchaind/source/linux/go1.10.1",
    network: {
      localAddress: "54.37.208.44:59446",
      remoteAddress: "185.143.172.155:31440"
    },
    protocols: {
      web: {
        difficulty: 981064069538,
        head: "0x3f031a49ff37e8f0c2e4b5ee68f94ded3e95ed10e4a1acdabd25da0937673629",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "33f1c6a9fc7e32070b8dfa654ddd18fd3cc8c11f9f21d371414634e8caca758a4166c5caca7f555c0d8481e80452492d1b4fb6b5cc71024858492f35c63737d4",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:33636",
      remoteAddress: "212.32.255.195:31440"
    },
    protocols: {
      web: {
        difficulty: 981113412374,
        head: "0x3f031a49ff37e8f0c2e4b5ee68f94ded3e95ed10e4a1acdabd25da0937673629",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "3900a24a0cadef37fcb28f55bcf566056946274e149e4aabec4885eccd30984ea33849e50803b88b5079255ff9de4c5716a136cd029c401d97f49755f68734b3",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:53302",
      remoteAddress: "212.32.255.76:31440"
    },
    protocols: {
      web: {
        difficulty: 981150530458,
        head: "0x3f031a49ff37e8f0c2e4b5ee68f94ded3e95ed10e4a1acdabd25da0937673629",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "3f23e222ac0463133ce5310b9a1994e171c46a18504501fa4596a4690981472e7ca2b3bb3f90ceae348ac1b7c5e2186b1b35d9825950fbdfff0d3d47c2b6917d",
    name: "webchaind/source/windows/go1.10.1",
    network: {
      localAddress: "54.37.208.44:33110",
      remoteAddress: "220.233.171.11:31440"
    },
    protocols: {
      web: {
        difficulty: 981131909708,
        head: "0xbb8ca062159819cedcbce4a740dab670c3c8f519ba8490685df34d6631157856",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "686afd11a8ee62a9197627926a6a9f3e7a425300c33b38ccabd74872f2eeb80fc1e2b72d8bebac7fb74234d57857557e153e7607219d32df670094588ada837a",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:41410",
      remoteAddress: "212.32.255.135:31440"
    },
    protocols: {
      web: {
        difficulty: 981194581840,
        head: "0x4a431467ff8d60987d92fb365fadc030974af2e363be2dc73202fac6a1cebe3c",
        version: 63
      }
    }
}, {
    caps: ["web/63"],
    id: "7c80710a411923a62984890aca68e924e8503a30a212a4465e7a4ac8eae9c95773c2613c238726043b9ffa8426fd093ac4026369236332aa89301fbb6047490d",
    name: "webchaind/source/windows/go1.10.1",
    network: {
      localAddress: "54.37.208.44:31440",
      remoteAddress: "80.60.177.191:50648"
    },
    protocols: {
      web: {
        difficulty: 981163058325,
        head: "0x3f031a49ff37e8f0c2e4b5ee68f94ded3e95ed10e4a1acdabd25da0937673629",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "9fa317a4f3d99ea537f7529953d1ffe6aa3377a7f534046716ac7de80c2b05a20880d7c7f28f7e31f82867ee7d1a0a7727a3af495327c0212b5fa9c73cd9f491",
    name: "webchaind/source/linux/go1.9.4",
    network: {
      localAddress: "54.37.208.44:49404",
      remoteAddress: "139.99.43.200:31440"
    },
    protocols: {
      web: {
        difficulty: 981207330274,
        head: "0x856e2b75ebcca97cdc124f4edab83b5e201a3f1d8c03233607c94d074977d67c",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "b8ec709dfdd488697814e5a05d7e537cc104cbb576cdf93abfb19e13798e2372c6714a560ac3850cca3501d1a09e368e514f8a85bb306e575a86244ebc1f2665",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:58216",
      remoteAddress: "212.32.255.14:31440"
    },
    protocols: {
      web: {
        difficulty: 981207330274,
        head: "0x856e2b75ebcca97cdc124f4edab83b5e201a3f1d8c03233607c94d074977d67c",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "b93c169441427d882df885e67740187ff874d100fa137a61c1722079a4ff6fb16db0f096cb67117ef3cc66d4fe1829c491dd19c40a3da13beb668bf13518560b",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:43392",
      remoteAddress: "212.32.255.130:31440"
    },
    protocols: {
      web: {
        difficulty: 981207330274,
        head: "0x856e2b75ebcca97cdc124f4edab83b5e201a3f1d8c03233607c94d074977d67c",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "c1e26597eb5a2cb85a03a6e6a20fdd4f8a762ebb2d91754233413c0eab92da2f2c3c48650faf02e75b83e9e804f30c1ca42d2600aeae80f2147a79d002f430bc",
    name: "webchaind/source/windows/go1.10.1",
    network: {
      localAddress: "54.37.208.44:31440",
      remoteAddress: "60.175.196.234:59107"
    },
    protocols: {
      web: {
        difficulty: 981175617433,
        head: "0xbb8ca062159819cedcbce4a740dab670c3c8f519ba8490685df34d6631157856",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "c6ec9af50be804e32b73f0a24f145b55035d48da4497f9f1cdfd8dfe669288dd0ad39918bfd59a32e4a068daaec146e23381c10c7f55b45f586e6ad14b2071bc",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:31440",
      remoteAddress: "212.32.255.80:42314"
    },
    protocols: {
      web: {
        difficulty: 981188239335,
        head: "0x3f031a49ff37e8f0c2e4b5ee68f94ded3e95ed10e4a1acdabd25da0937673629",
        version: 63
      }
    }
}]

```

### admin_setSolc

The `setSolc` administrative method sets the Solidity compiler path to be used by the node when
invoking the `eth_compileSolidity` RPC method. The Solidity compiler path defaults to `/usr/bin/solc`
if not set, so you only need to change it for using a non-standard compiler location.

The method accepts an absolute path to the Solidity compiler to use (specifying a relative path
would depend on the current – to the user unknown – working directory of Webchaind), and returns the
version string reported by `solc --version`.

| Client  | Method invocation                               |
|:-------:|-------------------------------------------------|
| Go      | `admin.SetSolc(path string) (string, error`)    |
| Console | `admin.setSolc(path)`                           |
| RPC     | `{"method": "admin_setSolc", "params": [path]}` |

#### Example

```javascript
> admin.setSolc("/usr/bin/solc")
"solc, the solidity compiler commandline interface\nVersion: 0.3.2-0/Release-Linux/g++/Interpreter\n\npath: /usr/bin/solc"
```

### admin_startRPC

The `startRPC` administrative method starts an HTTP based [JSON RPC](http://www.jsonrpc.org/specification)
API webserver to handle client requests. All the parameters are optional:

* `host`: network interface to open the listener socket on (defaults to `"localhost"`)
* `port`: network port to open the listener socket on (defaults to `39573`)
* `cors`: [cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) header to use (defaults to `""`)
* `apis`: API modules to offer over this interface (defaults to `"webchain,net,web3"`)

The method returns a boolean flag specifying whether the HTTP RPC listener was opened or not. Please note, only one HTTP endpoint is allowed to be active at any time.

| Client  | Method invocation                                                                             |
|:-------:|-----------------------------------------------------------------------------------------------|
| Go      | `admin.StartRPC(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startRPC(host, port, cors, apis)`                                                      |
| RPC     | `{"method": "admin_startRPC", "params": [host, port, cors, apis]}`                            |

#### Example

```javascript
> admin.startRPC("127.0.0.1", 39573)
true
```

### admin_startWS

The `startWS` administrative method starts an WebSocket based [JSON RPC](http://www.jsonrpc.org/specification)
API webserver to handle client requests. All the parameters are optional:

* `host`: network interface to open the listener socket on (defaults to `"localhost"`)
* `port`: network port to open the listener socket on (defaults to `39573`)
* `cors`: [cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) header to use (defaults to `""`)
* `apis`: API modules to offer over this interface (defaults to `"webchain,net,web3"`)

The method returns a boolean flag specifying whether the WebSocket RPC listener was opened or not. Please note, only one WebSocket endpoint is allowed to be active at any time.

| Client  | Method invocation                                                                             |
|:-------:|-----------------------------------------------------------------------------------------------|
| Go      | `admin.StartWS(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startWS(host, port, cors, apis)`                                                      |
| RPC     | `{"method": "admin_startWS", "params": [host, port, cors, apis]}`                            |

#### Example

```javascript
> admin.startWS("127.0.0.1", 39573)
true
```

### admin_stopRPC

The `stopRPC` administrative method closes the currently open HTTP RPC endpoint. As the node can only have a single HTTP endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation               |
|:-------:|---------------------------------|
| Go      | `admin.StopRPC() (bool, error`) |
| Console | `admin.stopRPC()`               |
| RPC     | `{"method": "admin_stopRPC"`    |

#### Example

```javascript
> admin.stopRPC()
true
```

### admin_stopWS

The `stopWS` administrative method closes the currently open WebSocket RPC endpoint. As the node can only have a single WebSocket endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation              |
|:-------:|--------------------------------|
| Go      | `admin.StopWS() (bool, error`) |
| Console | `admin.stopWS()`               |
| RPC     | `{"method": "admin_stopWS"`    |

#### Example

```javascript
> admin.stopWS()
true
```

## Debug

The `debug` API gives you access to several non-standard RPC methods, which will allow you to inspect,
debug and set certain debugging flags during runtime.


### debug_backtraceAt

Sets the logging backtrace location. When a backtrace location
is set and a log message is emitted at that location, the stack
of the goroutine executing the log statement will be printed to stderr.

The location is specified as `<filename>:<line>`.

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|
| Console | `debug.backtraceAt(string)`                           |
| RPC     | `{"method": "debug_backtraceAt", "params": [string]}` |

Example:

``` javascript
> debug.backtraceAt("server.go:443")
```

### debug_blockProfile

Turns on block profiling for the given duration and writes
profile data to disk. It uses a profile rate of 1 for most
accurate information. If a different rate is desired, set
the rate and write the profile manually using
`debug_writeBlockProfile`.

| Client  | Method invocation                                              |
|:-------:|----------------------------------------------------------------|
| Console | `debug.blockProfile(file, seconds)`                            |
| RPC     | `{"method": "debug_blockProfile", "params": [string, number]}` |

### debug_cpuProfile

Turns on CPU profiling for the given duration and writes
profile data to disk.

| Client  | Method invocation                                            |
|:-------:|--------------------------------------------------------------|
| Console | `debug.cpuProfile(file, seconds)`                            |
| RPC     | `{"method": "debug_cpuProfile", "params": [string, number]}` |

### debug_dumpBlock

Retrieves the state that corresponds to the block number and returns a list of accounts (including
storage and code).

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|
| Go      | `debug.DumpBlock(number uint64) (state.World, error)` |
| Console | `debug.traceBlockByHash(number, [options])`           |
| RPC     | `{"method": "debug_dumpBlock", "params": [number]}`   |

#### Example

```javascript
> debug.dumpBlock(100)
{
  accounts: {
    8cc415d55815d092d59d1ff66bd751bae519c9ec: {
      balance: "350000000000000000000000000",
      code: "",
      codeHash: "c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470",
      nonce: 0,
      root: "56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      storage: {}
    },
    9bb1faef5dbb862af015d83c2c473182fb8fb5da: {
      balance: "5003125000000000000000",
      code: "",
      codeHash: "c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470",
      nonce: 0,
      root: "56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      storage: {}
    }
  },
  root: "799858eef322c63a62bf4f4ae61ae569f55a4d2cd4b65f3c106d3f0b233e1261"
}
```

### debug_gcStats

Returns GC statistics.

See https://golang.org/pkg/runtime/debug/#GCStats for information about
the fields of the returned object.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.gcStats()`                                 |
| RPC     | `{"method": "debug_gcStats", "params": []}`       |

### debug_getBlockRlp

Retrieves and returns the RLP encoded block by number.

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|
| Go      | `debug.GetBlockRlp(number uint64) (string, error)`    |
| Console | `debug.getBlockRlp(number, [options])`                |
| RPC     | `{"method": "debug_getBlockRlp", "params": [number]}` |


### debug_goTrace

Turns on Go runtime tracing for the given duration and writes
trace data to disk.

| Client  | Method invocation                                         |
|:-------:|-----------------------------------------------------------|
| Console | `debug.goTrace(file, seconds)`                            |
| RPC     | `{"method": "debug_goTrace", "params": [string, number]}` |

### debug_memStats

Returns detailed runtime memory statistics.

See https://golang.org/pkg/runtime/#MemStats for information about
the fields of the returned object.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.memStats()`                                |
| RPC     | `{"method": "debug_memStats", "params": []}`      |

### debug_seedHash

Fetches and retrieves the seed hash of the block by number

| Client  | Method invocation                                  |
|:-------:|----------------------------------------------------|
| Go      | `debug.SeedHash(number uint64) (string, error)`    |
| Console | `debug.seedHash(number, [options])`                |
| RPC     | `{"method": "debug_seedHash", "params": [number]}` |

### debug_setHead

Sets the current head of the local chain by block number. **Note**, this is a
destructive action and may severely damage your chain. Use with *extreme* caution.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Go      | `debug.SetHead(number uint64)`                    |
| Console | `debug.setHead(number)`                           |
| RPC     | `{"method": "debug_setHead", "params": [number]}` |

References:

### debug_setBlockProfileRate

Sets the rate (in samples/sec) of goroutine block profile
data collection. A non-zero rate enables block profiling,
setting it to zero stops the profile. Collected profile data
can be written using `debug_writeBlockProfile`.

| Client  | Method invocation                                             |
|:-------:|---------------------------------------------------------------|
| Console | `debug.setBlockProfileRate(rate)`                             |
| RPC     | `{"method": "debug_setBlockProfileRate", "params": [number]}` |

### debug_stacks

Returns a printed representation of the stacks of all goroutines.
Note that the web3 wrapper for this method takes care of the printing
and does not return the string.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.stacks()`                                  |
| RPC     | `{"method": "debug_stacks", "params": []}`        |

### debug_startCPUProfile

Turns on CPU profiling indefinitely, writing to the given file.

| Client  | Method invocation                                         |
|:-------:|-----------------------------------------------------------|
| Console | `debug.startCPUProfile(file)`                             |
| RPC     | `{"method": "debug_startCPUProfile", "params": [string]}` |

### debug_startGoTrace

Starts writing a Go runtime trace to the given file.

| Client  | Method invocation                                      |
|:-------:|--------------------------------------------------------|
| Console | `debug.startGoTrace(file)`                             |
| RPC     | `{"method": "debug_startGoTrace", "params": [string]}` |

### debug_stopCPUProfile

Stops an ongoing CPU profile.

| Client  | Method invocation                                  |
|:-------:|----------------------------------------------------|
| Console | `debug.stopCPUProfile()`                           |
| RPC     | `{"method": "debug_stopCPUProfile", "params": []}` |

### debug_stopGoTrace

Stops writing the Go runtime trace.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.startGoTrace(file)`                        |
| RPC     | `{"method": "debug_stopGoTrace", "params": []}`   |

### debug_traceBlock

The `traceBlock` method will return a full stack trace of all invoked opcodes of all transaction
that were included included in this block. **Note**, the parent of this block must be present or
it will fail.

| Client  | Method invocation                                                        |
|:-------:|--------------------------------------------------------------------------|
| Go      | `debug.TraceBlock(blockRlp []byte, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlock(tblockRlp, [options])`                                 |
| RPC     | `{"method": "debug_traceBlock", "params": [blockRlp, {}]}`               |

#### Example

```javascript
> debug.traceBlock("0xblock_rlp")
{
  gas: 85301,
  returnValue: "",
  structLogs: [{
      depth: 1,
      error: "",
      gas: 162106,
      gasCost: 3,
      memory: null,
      op: "PUSH1",
      pc: 0,
      stack: [],
      storage: {}
  },
    /* snip */
  {
      depth: 1,
      error: "",
      gas: 100000,
      gasCost: 0,
      memory: ["0000000000000000000000000000000000000000000000000000000000000006", "0000000000000000000000000000000000000000000000000000000000000000", "0000000000000000000000000000000000000000000000000000000000000060"],
      op: "STOP",
      pc: 120,
      stack: ["00000000000000000000000000000000000000000000000000000000d67cbec9"],
      storage: {
        0000000000000000000000000000000000000000000000000000000000000004: "8241fa522772837f0d05511f20caa6da1d5a3209000000000000000400000001",
        0000000000000000000000000000000000000000000000000000000000000006: "0000000000000000000000000000000000000000000000000000000000000001",
        f652222313e28459528d920b65115c16c04f3efc82aaedc97be59f3f377c0d3f: "00000000000000000000000002e816afc1b5c0f39852131959d946eb3b07b5ad"
      }
  }]
```

### debug_traceBlockByNumber

Similar to [debug_traceBlock](#debug_traceBlock), `traceBlockByNumber` accepts a block number and will replay the
block that is already present in the database.

| Client  | Method invocation                                                              |
|:-------:|--------------------------------------------------------------------------------|
| Go      | `debug.TraceBlockByNumber(number uint64, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockByNumber(number, [options])`                                  |
| RPC     | `{"method": "debug_traceBlockByNumber", "params": [number, {}]}`               |

### debug_traceBlockByHash

Similar to [debug_traceBlock](#debug_traceBlock), `traceBlockByHash` accepts a block hash and will replay the
block that is already present in the database.

| Client  | Method invocation                                                               |
|:-------:|---------------------------------------------------------------------------------|
| Go      | `debug.TraceBlockByHash(hash common.Hash, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockByHash(hash, [options])`                                       |
| RPC     | `{"method": "debug_traceBlockByHash", "params": [hash {}]}`                     |

### debug_traceBlockFromFile

Similar to [debug_traceBlock](#debug_traceBlock), `traceBlockFromFile` accepts a file containing the RLP of the block.

| Client  | Method invocation                                                                |
|:-------:|----------------------------------------------------------------------------------|
| Go      | `debug.TraceBlockFromFile(fileName string, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockFromFile(fileName, [options])`                                  |
| RPC     | `{"method": "debug_traceBlockFromFile", "params": [fileName, {}]}`               |


### debug_traceTransaction

The `traceTransaction` debugging method will attempt to run the transaction in the exact same manner
as it was executed on the network. It will replay any transaction that may have been executed prior
to this one before it will finally attempt to execute the transaction that corresponds to the given
hash.

In addition to the hash of the transaction you may give it a secondary *optional* argument, which
specifies the options for this specific call. The possible options are:

* `disableStorage`: `BOOL`. Setting this to true will disable storage capture (default = false).
* `disableMemory`: `BOOL`. Setting this to true will disable memory capture (default = false).
* `disableStack`: `BOOL`. Setting this to true will disable stack capture (default = false).
* `fullStorage`: `BOOL`. Setting this to true will return you, for each opcode, the full storage,
    including everything which hasn't changed. This is a slow process and is therefor defaulted to `false`. By default it will only ever give you the changed storage values.
* `tracer`: `STRING`. Setting this will enable JavaScript-based transaction tracing, described below. If set, the previous four arguments will be ignored.
* `timeout`: `STRING`. Overrides the default timeout of 5 seconds for JavaScript-based tracing calls. Valid values are described [here](https://golang.org/pkg/time/#ParseDuration).

| Client  | Method invocation                                                                            |
|:-------:|----------------------------------------------------------------------------------------------|
| Go      | `debug.TraceTransaction(txHash common.Hash, logger *vm.LogConfig) (*ExecutionResurt, error)` |
| Console | `debug.traceTransaction(txHash, [options])`                                                  |
| RPC     | `{"method": "debug_traceTransaction", "params": [txHash, {}]}`                               |

#### Example

```javascript
> debug.traceTransaction("0x2059dd53ecac9827faad14d364f9e04b1d5fe5b506e3acc886eff7a6f88a696a")
{
  gas: 85301,
  returnValue: "",
  structLogs: [{
      depth: 1,
      error: "",
      gas: 162106,
      gasCost: 3,
      memory: null,
      op: "PUSH1",
      pc: 0,
      stack: [],
      storage: {}
  },
    /* snip */
  {
      depth: 1,
      error: "",
      gas: 100000,
      gasCost: 0,
      memory: ["0000000000000000000000000000000000000000000000000000000000000006", "0000000000000000000000000000000000000000000000000000000000000000", "0000000000000000000000000000000000000000000000000000000000000060"],
      op: "STOP",
      pc: 120,
      stack: ["00000000000000000000000000000000000000000000000000000000d67cbec9"],
      storage: {
        0000000000000000000000000000000000000000000000000000000000000004: "8241fa522772837f0d05511f20caa6da1d5a3209000000000000000400000001",
        0000000000000000000000000000000000000000000000000000000000000006: "0000000000000000000000000000000000000000000000000000000000000001",
        f652222313e28459528d920b65115c16c04f3efc82aaedc97be59f3f377c0d3f: "00000000000000000000000002e816afc1b5c0f39852131959d946eb3b07b5ad"
      }
  }]
```

#### JavaScript-based tracing
Specifying the `tracer` option in the second argument enables JavaScript-based tracing. In this mode, `tracer` is interpreted as a JavaScript expression that is expected to evaluate to an object with (at least) two methods, named `step` and `result`.

`step`is a function that takes two arguments, log and db, and is called for each step of the EVM, or when an error occurs, as the specified transaction is traced.

`log` has the following fields:

 - `pc`: Number, the current program counter
 - `op`: Object, an OpCode object representing the current opcode
 - `gas`: Number, the amount of gas remaining
 - `gasPrice`: Number, the cost in wei of each unit of gas
 - `memory`: Object, a structure representing the contract's memory space
 - `stack`: array[big.Int], the EVM execution stack
 - `depth`: The execution depth
 - `account`: The address of the account executing the current operation
 - `err`: If an error occured, information about the error

If `err` is non-null, all other fields should be ignored.

For efficiency, the same `log` object is reused on each execution step, updated with current values; make sure to copy values you want to preserve beyond the current call. For instance, this step function will not work:

    function(log) {
      this.logs.append(log);
    }

But this step function will:

    function(log) {
      this.logs.append({gas: log.gas, pc: log.pc, ...});
    }

`log.op` has the following methods:

 - `isPush()` - returns true iff the opcode is a PUSHn
 - `toString()` - returns the string representation of the opcode
 - `toNumber()` - returns the opcode's number

`log.memory` has the following methods:

 - `slice(start, stop)` - returns the specified segment of memory as a byte slice
 - `length()` - returns the length of the memory

`log.stack` has the following methods:

 - `peek(idx)` - returns the idx-th element from the top of the stack (0 is the topmost element) as a big.Int
 - `length()` - returns the number of elements in the stack

`db` has the following methods:

 - `getBalance(address)` - returns a `big.Int` with the specified account's balance
 - `getNonce(address)` - returns a Number with the specified account's nonce
 - `getCode(address)` - returns a byte slice with the code for the specified account
 - `getState(address, hash)` - returns the state value for the specified account and the specified hash
 - `exists(address)` - returns true if the specified address exists

The second function, 'result', takes no arguments, and is expected to return a JSON-serializable value to return to the RPC caller.

If the step function throws an exception or executes an illegal operation at any point, it will not be called on any further VM steps, and the error will be returned to the caller.

Note that several values are Golang big.Int objects, not JavaScript numbers or JS bigints. As such, they have the same interface as described in the godocs. Their default serialization to JSON is as a Javascript number; to serialize large numbers accurately call `.String()` on them. For convenience, `big.NewInt(x)` is provided, and will convert a uint to a Go BigInt.

Usage example, returns the top element of the stack at each CALL opcode only:

    debug.traceTransaction(txhash, {tracer: '{data: [], step: function(log) { if(log.op.toString() == "CALL") this.data.push(log.stack.peek(0)); }, result: function() { return this.data; }}'});

### debug_verbosity

Sets the logging verbosity ceiling. Log messages with level 
up to and including the given level will be printed.

The verbosity of individual packages and source files
can be raised using `debug_vmodule`.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.verbosity(level)`                          |
| RPC     | `{"method": "debug_vmodule", "params": [number]}` |

### debug_vmodule

Sets the logging verbosity pattern.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Console | `debug.vmodule(string)`                           |
| RPC     | `{"method": "debug_vmodule", "params": [string]}` |


#### Examples

If you want to see messages from a particular Go package (directory)
and all subdirectories, use:

``` javascript
> debug.vmodule("eth/*=6")
```

If you want to restrict messages to a particular package (e.g. p2p)
but exclude subdirectories, use:

``` javascript
> debug.vmodule("p2p=6")
```

If you want to see log messages from a particular source file, use

``` javascript
> debug.vmodule("server.go=6")
```

### debug_writeBlockProfile

Writes a goroutine blocking profile to the given file.

| Client  | Method invocation                                           |
|:-------:|-------------------------------------------------------------|
| Console | `debug.writeBlockProfile(file)`                             |
| RPC     | `{"method": "debug_writeBlockProfile", "params": [string]}` |

### debug_writeMemProfile

Writes an allocation profile to the given file.
Note that the profiling rate cannot be set through the API,
it must be set on the command line using the `--memprofilerate`
flag.

| Client  | Method invocation                                           |
|:-------:|-------------------------------------------------------------|
| Console | `debug.writeMemProfile(file string)`                        |
| RPC     | `{"method": "debug_writeBlockProfile", "params": [string]}` |

## Miner

The `miner` API allows you to remote control the node's mining operation and set various
mining specific settings.

### miner_makeDAG

Initiates a new DAG creation process for the given block number. This procces is 
required for the CPU mining operations unless [auto DAG generation](#miner_startautodag) is
turned on. This also allows you to create DAGs far in advance and might be diserable for slower
running devices.

| Client  | Method invocation                                 |
|:-------:|---------------------------------------------------|
| Go      | `miner.MakeDAG(number *rpc.HexNumber) bool`       |
| Console | `miner.makeDAG(number)`                           |
| RPC     | `{"method": "miner_makeDAG", "params": [number]}` |

### miner_setExtra

Sets the extra data a miner can include when miner blocks. This is capped at
32 bytes.

| Client  | Method invocation                                  |
|:-------:|----------------------------------------------------|
| Go      | `miner.setExtra(extra string) (bool, error)`       |
| Console | `miner.setExtra(string)`                           |
| RPC     | `{"method": "miner_setExtra", "params": [string]}` |


### miner_setGasPrice

Sets the minimal accepted gas price when mining transactions. Any transactions that are
below this limit are excluded from the mining process.

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|
| Go      | `miner.setGasPrice(number *rpc.HexNumber) bool`       |
| Console | `miner.setGasPrice(number)`                           |
| RPC     | `{"method": "miner_setGasPrice", "params": [number]}` |

### miner_start

Start the CPU mining process with the given number of threads and generate a new DAG
if need be.

| Client  | Method invocation                                   |
|:-------:|-----------------------------------------------------|
| Go      | `miner.Start(threads *rpc.HexNumber) (bool, error)` |
| Console | `miner.start(number)`                               |
| RPC     | `{"method": "miner_start", "params": [number]}`     |

### miner_startAutoDAG

Pregenerate the DAG, this will allow for a seamless transition between the different
epochs. If not enabled the miner will need to generate the DAG when a new epoch begins
(each 30k blocks). This takes some time and will stop the miner until the DAG is
generated.

| Client  | Method invocation                                      |
|:-------:|--------------------------------------------------------|
| Go      | `miner.StartAutoDAG() bool`                            |
| Console | `miner.startAutoDAG()`                                 |
| RPC     | `{"method": "miner_startAutoDAG", "params": [number]}` |

### miner_stop

Stop the CPU mining operation.

| Client  | Method invocation                            |
|:-------:|----------------------------------------------|
| Go      | `miner.Stop() bool`                          |
| Console | `miner.stop()`                               |
| RPC     | `{"method": "miner_stop", "params": []}`     |

### miner_stopAutoDAG

Stop DAG pregeneration.

| Client  | Method invocation                               |
|:-------:|-------------------------------------------------|
| Go      | `miner.StopAutoDAG() bool`                      |
| Console | `miner.setGasPrice()`                           |
| RPC     | `{"method": "miner_stopAutoDAG", "params": []}` |


## Personal

The personal API manages private keys in the key store.

### personal_importRawKey

Imports the given unencrypted private key (hex string) into the key store,
encrypting it with the passphrase.

Returns the address of the new account.
 
| Client    | Method invocation                                                 |
| :-------: | ----------------------------------------------------------------- |
| Console   | `personal.importRawKey(keydata, passphrase)`                      |
| RPC       | `{"method": "personal_importRawKey", "params": [string, string]}` |

### personal_listAccounts

Returns all the Webchain account addresses of all keys
in the key store.

| Client    | Method invocation                                   |
| :-------: | --------------------------------------------------- |
| Console   | `personal.listAccounts`                             |
| RPC       | `{"method": "personal_listAccounts", "params": []}` |

#### Example

``` javascript
> personal.listAccounts
["0x5e97870f263700f46aa00d967821199b9bc5a120", "0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cedc"]
```

### personal_lockAccount

Removes the private key with given address from memory.
The account can no longer be used to send transactions.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `personal.lockAccount(address)`                          |
| RPC       | `{"method": "personal_lockAccount", "params": [string]}` |

### personal_newAccount

Generates a new private key and stores it in the key store directory.
The key file is encrypted with the given passphrase.
Returns the address of the new account.

At the webchaind console, `newAccount` will prompt for a passphrase when 
it is not supplied as the argument.

| Client    | Method invocation                                       |
| :-------: | ---------------------------------------------------     |
| Console   | `personal.newAccount()`                                 |
| RPC       | `{"method": "personal_newAccount", "params": [string]}` |

#### Example
 
``` javascript
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x5e97870f263700f46aa00d967821199b9bc5a120"
```

The passphrase can also be supplied as a string.

``` javascript
> personal.newAccount("h4ck3r")
"0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cedc"
```

### personal_unlockAccount

Decrypts the key with the given address from the key store.

Both passphrase and unlock duration are optional when using the JavaScript console.
If the passphrase is not supplied as an argument, the console will prompt for
the passphrase interactively.

The unencrypted key will be held in memory until the unlock duration expires.
If the unlock duration defaults to 300 seconds. An explicit duration
of zero seconds unlocks the key until webchaind exits.

The account can be used with `eth_sign` and `eth_sendTransaction` while it is unlocked.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `personal.unlockAccount(address, passphrase, duration)`                    |
| RPC       | `{"method": "personal_unlockAccount", "params": [string, string, number]}` |

#### Examples

``` javascript
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120")
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

Supplying the passphrase and unlock duration as arguments:

``` javascript
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", "foo", 30)
true
```

If you want to type in the passphrase and stil override the default unlock duration,
pass `null` as the passphrase.

```
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", null, 30)
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

### personal_sendTransaction

Validate the given passphrase and submit transaction.

The transaction is the same argument as for `eth_sendTransaction` and contains the `from` address. If the passphrase can be used to decrypt the private key belogging to `tx.from` the transaction is verified, signed and send onto the network. The account is not unlocked globally in the node and cannot be used in other RPC calls.

| Client    | Method invocation                                                |
| :-------: | -----------------------------------------------------------------|
| Console   | `personal.sendTransaction(tx, passphrase)`                       |
| RPC       | `{"method": "personal_sendTransaction", "params": [tx, string]}` |

*Note, prior to Webchaind 1.5, please use `personal_signAndSendTransaction` as that was the original introductory name and only later renamed to the current final version.*

#### Examples

``` javascript
> var tx = {from: "0x391694e7e0b0cce554cb130d723a9d27458f9298", to: "0xafa3f8684e54059998bc3a7b0d2b0da075154d66", value: web3.toWei(1.23, "ether")}
undefined
> personal.sendTransaction(tx, "passphrase")
0x8474441674cdd47b35b875fd1a530b800b51a5264b9975fb21129eeb8c18582f
```

## Txpool

The `txpool` API gives you access to several non-standard RPC methods to inspect the contents of the
transaction pool containing all the currently pending transactions as well as the ones queued for
future processing.

### txpool_content

The `content` inspection property can be queried to list the exact details of all the transactions
currently pending for inclusion in the next block(s), as well as the ones that are being scheduled
for future execution only.

The result is an object with two fields `pending` and `queued`. Each of these fields are associative
arrays, in which each entry maps an origin-address to a batch of scheduled transactions. These batches
themselves are maps associating nonces with actual transactions.

Please note, there may be multiple transactions associated with the same account and nonce. This can
happen if the user broadcast mutliple ones with varying gas allowances (or even complerely different
transactions).

| Client  | Method invocation                                                       |
|:-------:|-------------------------------------------------------------------------|
| Go      | `txpool.Content() (map[string]map[string]map[string][]*RPCTransaction)` |
| Console | `txpool.content`                                                        |
| RPC     | `{"method": "txpool_content"}`                                          |

#### Example

```javascript
> txpool.content
{
  pending: {
    0x6b1a97dafcd969913ba3cde6c7e7faa7a0fc84ec: {
      2235: [{...}]
    },
    0x9bb1faef5dbb862af015d83c2c473182fb8fb5da: {
      63199: [{...}]
    },
    0xdb43d2d34ab5a6db6cebfc82f88df6163a09e7c1: {
      12867: [{...}]
    }
  },
  queued: {}
}

```

### txpool_inspect

The `inspect` inspection property can be queried to list a textual summary of all the transactions
currently pending for inclusion in the next block(s), as well as the ones that are being scheduled
for future execution only. This is a method specifically tailored to developers to quickly see the
transactions in the pool and find any potential issues.

The result is an object with two fields `pending` and `queued`. Each of these fields are associative
arrays, in which each entry maps an origin-address to a batch of scheduled transactions. These batches
themselves are maps associating nonces with transactions summary strings.

Please note, there may be multiple transactions associated with the same account and nonce. This can
happen if the user broadcast mutliple ones with varying gas allowances (or even complerely different
transactions).

| Client  | Method invocation                                              |
|:-------:|----------------------------------------------------------------|
| Go      | `txpool.Inspect() (map[string]map[string]map[string][]string)` |
| Console | `txpool.inspect`                                               |
| RPC     | `{"method": "txpool_inspect"}`                                 |

#### Example

```javascript
> txpool.inspect
{
  pending: {
    0x77a545aae4bb3179ded793169be702976571f13e: {
      10280: ["0x2a42292799d49895a4c8d39411ae735e82987008: 6241150500000000000 wei + 90000 × 200000000000 gas"]
    },
    0x9bb1faef5dbb862af015d83c2c473182fb8fb5da: {
      63208: ["0x098aafd9a732ee429a0d8d783178421c24c54d85: 161159099967000000000 wei + 90000 × 200000000000 gas"]
    },
    0xdb43d2d34ab5a6db6cebfc82f88df6163a09e7c1: {
      12876: ["0xaad06622a3453d6258fe52f50cb130d3dc1c98c5: 163032070080000000000 wei + 90000 × 200000000000 gas"]
    }
  },
  queued: {}
}
```

### txpool_status

The `status` inspection property can be queried for the number of transactions currently pending for
inclusion in the next block(s), as well as the ones that are being scheduled for future execution only.

The result is an object with two fields `pending` and `queued`, each of which is a counter representing
the number of transactions in that particular state.

| Client  | Method invocation                             |
|:-------:|-----------------------------------------------|
| Go      | `txpool.Status() (map[string]*rpc.HexNumber)` |
| Console | `txpool.status`                               |
| RPC     | `{"method": "txpool_status"}`                 |

#### Example

```javascript
> txpool.status
{
  pending: 10,
  queued: 7
}
```