# Voting DApp (v2)

A time-limited election on Ethereum. The smart contract holds the candidates and the votes, and an **Express** server serves a web page where people vote through MetaMask.

## How it works

- [contracts/Voting.sol](contracts/Voting.sol) creates the candidates and a voting window (in minutes) at deployment. Each address can vote once. The owner can add candidates, and `getVotingStatus` and `getRemainingTime` report whether voting is open.
- [index.js](index.js) is an Express server that talks to the deployed contract with **ethers.js**.
- [index.html](index.html) and [ListVoters.html](ListVoters.html) are the voting page and the results page.

## Next step

`vote()` doesn't check the voting window yet, so votes are still accepted after it closes. Adding `require(block.timestamp < votingEnd)` would fix that.

## Run it

```bash
npm install
cp .env.example .env    # then fill in API_URL, PRIVATE_KEY and CONTRACT_ADDRESS
npx hardhat run scripts/deploy.js --network <your-network>
node index.js           # http://localhost:3000
```

Never commit your `.env`. It holds your wallet's private key.

## Tech

Solidity 0.8 · Hardhat · ethers.js · Express · MetaMask

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
