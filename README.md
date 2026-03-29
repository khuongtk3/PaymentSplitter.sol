# PaymentSplitter.sol
Contract deployed via Web3 PaymentSplitter.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract PaymentSplitter {
    function split(address payable _a, address payable _b) public payable {
        uint half = msg.value / 2;
        _a.transfer(half);
        _b.transfer(half);
    }
}
