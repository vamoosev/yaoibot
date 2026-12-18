# yaoibot

a sfw yaoi bot for discord, based on [yuribot](https://github.com/shabeille/yuribot)

it pulls posts tagged `yaoi` and `2boys` from safebooru (a sfw booru), keeps a cache of them, and picks one at random each time `/yaoi` is called. explicit tags and girl-focused tags are blacklisted on top of safebooru's own safe rating.

## commands

- `/yaoi` - sends a random yaoi image from the cache (optionally filter with comma-separated tags, e.g. `kiss,glasses`)
- `/affirmation` - tells you you're a good boy
- `/tagchart` - shows a chart of the frequency of tags passed into `/yaoi`

## setup

1. create a `.env` file with `TOKEN=your_discord_token`
2. install dependencies: `pip install -r requirements.txt`
3. run the bot: `python main.py`

## arguments

- `-c <number>`: how many posts the bot should store in its cache
- `-r <number>`: how many minutes the bot should wait before refreshing the post cache
- `-x`: embed the full image rather than the smaller sample image
- `-l`: fill the cache with latest posts instead of random ones
- `-b [tag1] [tag2] ...`: tags to blacklist (replaces the default blacklist, so include the defaults you still want)
- `-d [tag1] [tag2] ...`: tags to include in every request (default: `yaoi 2boys`)
