# SimpleNoteP.sol
Base - Smart Contract Deployed by Remix SimpleNote.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleNote {
    mapping(address => string) public notes;

    function setNote(string memory _note) public {
        notes[msg.sender] = _note;
    }

    function getMyNote() public view returns (string memory) {
        return notes[msg.sender];
    }
}
