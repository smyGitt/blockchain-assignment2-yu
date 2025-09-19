### Part A
- Contract address: ```0x5fbdb2315678afecb367f032d93f642f64180aa3```
- (I could not retrieve the rest of the information. I was running this locally using npx hardhat node)

### Part B
```
=== 0x03821f07e70c29a0b251720e60cbe826b313d0695a197e2a1fff6f0850a2fa4a ===
Status: Success
Block: 2n
Timestamp (UTC): 2025-09-19T02:28:35.000Z
From: 0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266
To: 0x5fbdb2315678afecb367f032d93f642f64180aa3
Nonce: 1
Gas limit: 29976n
Gas used: 26926n
Base fee per gas: 769606477n
Max fee per gas: 20000000000n
Max priority fee per gas: 1000000000n
Effective gas price: 1769606477n
Total fee (wei): 47648423999702n
Event: Transfer {
  from: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  to: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  value: 100000000000000000000n
}

=== 0x8547cdda09c7f4017ca2f8834cee9d799be4ab64cfbf5ace58813133820060c7 ===
Status: Success
Block: 3n
Timestamp (UTC): 2025-09-19T02:28:36.000Z
From: 0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266
To: 0x5fbdb2315678afecb367f032d93f642f64180aa3
Nonce: 2
Gas limit: 29976n
Gas used: 26926n
Base fee per gas: 673578355n
Max fee per gas: 22000000000n
Max priority fee per gas: 3000000000n
Effective gas price: 3673578355n
Total fee (wei): 98914770786730n
Event: Transfer {
  from: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  to: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  value: 50000000000000000000n
}

=== 0xaa5ab2b9cef7e8ebf544367fe4f71457ec5d1443bfa6a31958af5aad599253ef ===
Status: Success
Block: 4n
Timestamp (UTC): 2025-09-19T02:28:37.000Z
From: 0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266
To: 0x5fbdb2315678afecb367f032d93f642f64180aa3
Nonce: 3
Gas limit: 46379n
Gas used: 46379n
Base fee per gas: 589532201n
Max fee per gas: 21000000000n
Max priority fee per gas: 2000000000n
Effective gas price: 2589532201n
Total fee (wei): 120099913950179n
Event: Approval {
  owner: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  spender: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
  value: 25000000000000000000n
}
```
### Part C
- Which landed first?
  - the first transaction
- Which had higher effective gas price and priority tip?
  - the second transaction
- Brief EIP-1559 explanation.
  - EIP-1559 is a algorithm for controlling the transaction within the network. Base fee is set automatically according to the current demand, and the tip (aka priority fee) is a cost paid to get higher priority for the transaction validation.

### Part D
- For transaction 1
  - Raw value = 100000000000000000000
  - Human value = 100000000000000000000 / 10^18 = 100

### Screenshots
- Deploy
- ![alt text](image.png)

- Interact
- ![alt text](image-1.png)

- Analyze
- ![alt text](image-2.png)
- ![alt text](image-3.png)
