# Governance-Proposal-with-Quorum
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract Governance is Ownable {
    struct Proposal {
        string title;
        string description;
        uint256 forVotes;
        uint256 againstVotes;
        uint256 deadline;
        bool executed;
    }

    Proposal[] public proposals;

    event ProposalCreated(uint256 id, string title);
    event Voted(uint256 proposalId, address voter, bool support);

    constructor(address initialOwner) Ownable(initialOwner) {}

    function createProposal(string memory title, string memory description, uint256 durationDays) external onlyOwner {
        uint256 id = proposals.length;
        proposals.push(Proposal({
            title: title,
            description: description,
            forVotes: 0,
            againstVotes: 0,
            deadline: block.timestamp + durationDays * 1 days,
            executed: false
        }));
        emit ProposalCreated(id, title);
    }

    function vote(uint256 proposalId, bool support) external {
        Proposal storage p = proposals[proposalId];
        require(block.timestamp < p.deadline, "Voting ended");
        // Add voting power logic here in production
        if (support) p.forVotes++;
        else p.againstVotes++;
        emit Voted(proposalId, msg.sender, support);
    }
}
