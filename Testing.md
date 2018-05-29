# Running tests on webchaind
All commands (unless stated otherwise) are assumed to be run from `$GOPATH/src/github.com/webchain-network/webchaind/`. You should have the latest Go installed (>= 1.8).


Test the full codebase locally by changing to the repository directory and running
```shell
go test ./...
```

## Integration tests
Integration tests for Go are included in the `tests` directory and can be run with standard go testing (i.e. `go test`). To run all the integration tests simply run:
```shell
go test ./tests/
```

Run a specific module with:
```shell
go test ./core/...
```

Or a specific test file:
```shell
go test ./core/config_test.go
```

### Bats
Webchain uses [sstephenson/bats: Bash Automated Testing System](sstephenson/bats: Bash Automated Testing System) to test command line integration.

Run the bats tests with:
```shell
cd $GOPATH/src/github.com/webchain-network/webchaind/
bats cmd/webchaind
```

#### VM
[VM Test wiki](https://github.com/webchain-network/webchaind/tree/master/tests/files/VMTests)
```shell
go test ./tests/vm_test.go
```

#### State
[State Test wiki](https://github.com/webchain-network/webchaind/tree/master/tests/files/StateTests)
```shell
go test ./tests/state_test.go
```

#### Transaction
[Transaction Test wiki](https://github.com/webchain-network/webchaind/tree/master/tests/files/TransactionTests)
```shell
go test ./tests/transaction_test.go
```

#### Blockchain
[Blockchain Test wiki](https://github.com/webchain-network/webchaind/tree/master/tests/files/BlockchainTests) 
```shell
go test ./tests/block_test.go
```

