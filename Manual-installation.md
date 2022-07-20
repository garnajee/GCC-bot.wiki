# Create discord BOT & get a TOKEN

Follow these steps : [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token)

Thanks to the *reactiflux* community for writing these rules.

# Build docker image 

```bash
$ sudo docker build -t <name-of-docker> .
$ sudo docker run <name-of-docker>
```
`-t` for --tag: add a tag/name for your docker

To run in background the docker, add `-d`

* In interactive mode (if we have user input for example) :

```bash
$ sudo docker run -it <name-of-docker>
```