# Maitreya Quest

Maitreya Quest is a terminal text adventure set on Earth 100 years in the future. You start in a dimly lit studio apartment. Type commands to explore, interact with objects, and talk to people you meet.

The game is written in Go and uses Charmbracelet’s Bubble Tea, Bubbles, and Lip Gloss libraries for its terminal user interface.

## Install and run locally

Install [Go 1.26.2 or later](https://go.dev/dl/) and Git, then run these commands in a terminal.

```sh
git clone https://github.com/bobbythree/maitreya-quest.git
cd maitreya-quest
go run .
```

Go downloads the dependencies, builds the game, and starts it. At the prompt, try `look` or `inventory`. Press Ctrl+C to quit.
