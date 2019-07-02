# On Lichess

If you'd like to play Bad Gyal on a Raspberry PI 3, [you can find her here.](https://lichess.org/@/MiniHuman)

# Training the Ideal Sparring Partner

If you like to watch engines play against each other, these nets are not for you. They are designed to give humans good sparring partners.

How were they trained? By taking lichess games and producing Q and policy data from low depth SF10 searches. These are then trained against q+z. Basically we combine flawed human play with sf10 smarts (but not too smart) to give us a more swashbuckling and occasionally positional opponent.

The net will run on CPU or GPU as it is a 48x5 net.

# Releases

* [Bad Gyal 1](https://github.com/dkappe/leela-chess-weights/releases/tag/bad-gyal-1)