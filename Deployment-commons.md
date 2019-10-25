These things are useful for deployment, for both master node and service nodes.

## Running docker-compose stacks

A good way to run a stack is:

```
# Remove all old containers if desired:
#docker-compose down

# Start the stack in the background (but without attaching to the stdout/stderr of the stack, and without having the console tied to the service)
docker-compose up -d

# Attach to the stack's logs:
docker-compose logs --tail=100 -f

# Now you can safely quit ctrl-C to use the console again without quitting the stack!
```

To easily do this all the time, you can add this to your `~/.bashrc`:

```
alias dodownup="docker-compose down && docker-compose up -d && docker-compose logs --tail=100 -f"
alias doup="docker-compose up -d && docker-compose logs --tail=100 -f"
```


In general, we start a stack by running `docker-compose up` inside the stack's home directory (where the `docker-compose.yml` file is located). The stack starts running and its logs are printed to the screen. If you run `ctrl-C`, this will stop the stack. (Exiting the console / ssh session does not stop the stack.)

To avoid this, you can run in the `-d` mode, i.e. in the background (_detached_ mode).

To view the logs of a stack after you have exited the ssh session: `docker-compose logs --tail=all -f` (for all lines of log since the start of the stack, or `--tail=100` for 100 lines of log).



## Docker login

## SSL directory

## Healthcheck directories

## Installing docker

## Installing unison