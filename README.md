# base123qqw
0x9e4E1f2B064a489E48EB9b427fD0f742bdEb9e4C
import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20
FOLLOW_WINDOW = 30
MIN_FOLLOWERS = 10

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Calculating wallet influence...\n")

    last_block = w3.eth.block_number

    first_seen = defaultdict(dict)
    influence_score = defaultdict(int)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = sorted(
                    w3.eth.get_logs({
                        "fromBlock": current_block - WINDOW_BLOCKS,
                        "toBlock": current_block,
                        "topics": [TRANSFER_TOPIC]
                    }),
                    key=lambda x: (
                        x["blockNumber"],
                        x["logIndex"]
                    )
                )

                for log in logs:

                    token = log["address"]

                    wallet = decode_address(
                        log["topics"][2]
                    )

                    if wallet == ZERO:
                        continue

                    if token not in first_seen[wallet]:

                        first_seen[wallet][token] = (
                            log["blockNumber"]
                        )

                wallets = list(first_seen.keys())

                for leader in wallets:

                    for follower in wallets:

                        if leader == follower:
                            continue

                        common = (
                            first_seen[leader].keys()
                            &
                            first_seen[follower].keys()
                        )

                        for token in common:

                            leader_block = (
                                first_seen[leader][token]
                            )

                            follower_block = (
                                first_seen[follower][token]
                            )

                            if (
                                leader_block
                                <
                                follower_block
                                <=
                                leader_block
                                + FOLLOW_WINDOW
                            ):

                                influence_score[
                                    leader
                                ] += 1

                print(
                    f"\nBlocks "
                    f"{current_block-WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                ranking = sorted(

                    influence_score.items(),

                    key=lambda x: x[1],

                    reverse=True

                )

                for wallet, score in ranking:

                    if score >= MIN_FOLLOWERS:

                        print("⭐ Influential Wallet")
                        print("Wallet:", wallet)
                        print(
                            "Follower Score:",
                            score
                        )
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print(e)
            time.sleep(5)


if __name__ == "__main__":
    main()
