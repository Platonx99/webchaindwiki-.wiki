# Connecting to the network 

## How Peers Are Found

Webchaind continuously attempts to connect to other nodes on the network
until it has peers. If you have UPnP enabled on your router or run
ethereum on an Internet-facing server, it will also accept connections
from other nodes.

Webchaind finds peers through something called the discovery protocol. In
the discovery protocol, nodes are gossipping with each other to find
out about other nodes on the network. In order to get going initially,
webchaind uses a set of bootstrap nodes whose endpoints are recorded in the
source code.

To change the bootnodes on startup, use the `--bootnodes` option and
separate the nodes by commas. For example:

    webchaind --bootnodes enode://pubkey1@ip1:port1,enode://pubkey2@ip2:port2,enode://pubkey3@ip3:port3

## Common Problems With Connectivity

Sometimes you just can't get connected. The most common reasons are
as follows:

- Your local time might be incorrect. An accurate clock is required
  to participate in the Webchain network.  Check your OS for how to resync
  your clock (example sudo ntpdate -s time.nist.gov) because even 12
  seconds too fast can lead to 0 peers.
- Some firewall configurations can prevent UDP traffic from flowing.
  You can use the static nodes feature or `admin.addPeer()` on the console
  to configure connections by hand.

To start webchaind without the discovery protocol, you can use the `--nodiscover` parameter. You only want this is you are running a test node or an experimental test network with fixed nodes.

## Checking Connectivity

To check how many peers the client is connected to in the interactive console, the `net` module has two attributes give you info about the number of peers and whether you are a listening node.

```js
> net.listening
true
> net.peerCount
4
```

To get more information about the connected peers, such as IP address and port number, supported protocols, use the `peers()` function of the `admin` object. `admin.peers()` returns the list of currently connected peers.

```
> admin.peers
[{
    caps: ["web/62", "web/63"],
    id: "05c4c8851e97195145d20af9454d49f4f4e6f9b0edb44e274833ba4b43034af1a4cbc84a6f87aae10947e3eeca9e3975292ef981ec8c0bc6e23939f0817f8d2c",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:60254",
      remoteAddress: "212.32.255.133:31440"
    },
    protocols: {
      web: {
        difficulty: 955647825468,
        head: "0x16e3453e920eae55c76945ee94323c488fb93e23c3529f4a92c0aa9ac1c75ea4",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "3f23e222ac0463133ce5310b9a1994e171c46a18504501fa4596a4690981472e7ca2b3bb3f90ceae348ac1b7c5e2186b1b35d9825950fbdfff0d3d47c2b6917d",
    name: "webchaind/source/windows/go1.10.1",
    network: {
      localAddress: "54.37.208.44:59666",
      remoteAddress: "220.233.171.11:31440"
    },
    protocols: {
      web: {
        difficulty: 955647825468,
        head: "0x16e3453e920eae55c76945ee94323c488fb93e23c3529f4a92c0aa9ac1c75ea4",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "8b0aea00c6570f8c4409ddbdd5e5f8ea1b29f5c7ebb3b215da25241f09163ed633be411f419b9efc943c490070a0167980546415d965477cf9b8827cc71e9e50",
    name: "webchaind/source/windows/go1.10.1",
    network: {
      localAddress: "54.37.208.44:49132",
      remoteAddress: "220.92.195.124:31440"
    },
    protocols: {
      web: {
        difficulty: 955647825468,
        head: "0x16e3453e920eae55c76945ee94323c488fb93e23c3529f4a92c0aa9ac1c75ea4",
        version: 63
      }
    }
}, {
    caps: ["web/62", "web/63"],
    id: "f649ef9b7430846a817c1f20304197159d0f3c714cc6105870164696983fc1cb44f46a8d32808dc96b018c8ec54f0e37d5499a8d24f0c7c10f84f861d9c9fbaa",
    name: "webchaind/v0.1.0/linux/go1.10rc2",
    network: {
      localAddress: "54.37.208.44:43742",
      remoteAddress: "212.32.255.18:31440"
    },
    protocols: {
      web: {
        difficulty: 955647825468,
        head: "0x16e3453e920eae55c76945ee94323c488fb93e23c3529f4a92c0aa9ac1c75ea4",
        version: 63
      }
    }
}]
```


## Custom Networks

Sometimes you might not need to connect to the live public network,
you can instead choose to create your own private testnet. This is
very useful if you don't need to test external contracts and want just
to test the technology, because you won't have to compete with other
miners and will easily generate a lot of test ether to play around
(replace 12345 with any non-negative number):

	webchaind -—networkid="12345" console

## Static nodes

Webchaind also supports a feature called static nodes if you have certain
peers you always want to connect to. Static nodes are re-connected
on disconnects. You can configure permanent static nodes by putting something like
the following into `<datadir>/static-nodes.json`:

```js
[
  "enode://f4642fa65af50cfdea8fa7414a5def7bb7991478b768e296f5e4a54e8b995de102e0ceae2e826f293c481b5325f89be6d207b003382e18a8ecba66fbaf6416c0@33.4.2.1:30303",
  "enode://pubkey@ip:port"
]
```

You can also add static nodes at runtime via the js console using [`admin.addPeer()`](./JavaScript-Console#addpeer):

```js
admin.addPeer("enode://f4642fa65af50cfdea8fa7414a5def7bb7991478b768e296f5e4a54e8b995de102e0ceae2e826f293c481b5325f89be6d207b003382e18a8ecba66fbaf6416c0@33.4.2.1:30303")
```

Caveat: Currently the console is lacking support for removing a peer, increasing peercount or adding a non-static peer but not to keep try reconnecting.
