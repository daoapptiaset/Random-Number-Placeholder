# Random-Number-Placeholder
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract PseudoRandom {
    function getRandom() external view returns (uint256) {
        return uint256(keccak256(abi.encodePacked(block.timestamp, block.prevrandao, msg.sender)));
    }

    function flipCoin() external view returns (bool) {
        return (getRandom() % 2) == 0;
    }
}
