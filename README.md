# Auxion

## Overview

Auxion is a decentralized English auction platform for digital assets. It enables sellers to create auctions, bidders to place competitive bids, and ensures secure settlement through smart contract enforcement.

## Features

* Auction creation with item details, starting price, and duration
* Secure bidding with minimum increments
* Automatic outbid handling and refund
* Seller claim of proceeds after auction ends
* Auction cancellation and extension options
* Read-only queries for auction status, bid history, and time remaining

## Functions

### Public Functions

* `create-auction (item-name description starting-price duration)`
  Create a new auction with specified parameters.

* `place-bid (auction-id bid-amount)`
  Place a bid on an active auction with escrowed funds.

* `end-auction (auction-id)`
  Mark an auction as ended after its duration expires.

* `claim-proceeds (auction-id)`
  Seller claims winning bid proceeds after auction ends.

* `extend-auction (auction-id additional-blocks)`
  Seller extends auction duration before it ends.

* `cancel-auction (auction-id)`
  Seller cancels auction if no bids exist.

### Read-only Functions

* `get-auction (auction-id)`
  Retrieve auction details.

* `get-bid (auction-id bidder)`
  Get details of a specific bid.

* `get-bid-history (auction-id bid-number)`
  Retrieve bid history for an auction.

* `get-auction-count`
  Return the total number of auctions created.

* `is-auction-active (auction-id)`
  Check if an auction is active.

* `get-time-remaining (auction-id)`
  Get remaining time before auction ends.

* `get-minimum-bid (auction-id)`
  Return minimum bid required.

* `can-end-auction (auction-id)`
  Check if an auction is eligible to be ended.

## Data Structures

* **auctions**: Stores auction details including seller, item, prices, status, and timeline.
* **bids**: Tracks active bids per bidder with amounts and timestamps.
* **bid-history**: Maintains historical bid records for each auction.
* **escrow-balances**: Records escrowed STX for bidders.

## Error Codes

* `ERR-AUCTION-NOT-FOUND (u800)` Auction not found
* `ERR-AUCTION-ENDED (u801)` Auction already ended
* `ERR-BID-TOO-LOW (u802)` Bid does not meet minimum
* `ERR-NOT-AUTHORIZED (u803)` Unauthorized action
* `ERR-AUCTION-ACTIVE (u804)` Auction still active
* `ERR-NO-BIDS (u805)` No bids placed
* `ERR-ALREADY-CLAIMED (u806)` Auction proceeds already claimed
* `ERR-INVALID-DURATION (u807)` Invalid auction duration
