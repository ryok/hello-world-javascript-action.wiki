Welcome to the hello-world-javascript-action wiki!

Following   bbbccc sdaf asdfasdfadasfsadsafddsafdsdsafdfdsfadafdfdfdfsdasffd
cc asdafdasdfdsadsdf
comeaaaadsadf
asdfa

# Hello world javascript action

This action prints "Hello World" or "Hello" + the name of a person to greet to the log.

## Inputs

### `who-to-greet`

**Required** The name of the person to greet. Default `"World"`.

## Outputs

### `time`

The time we greeted you.

## Example usage

uses: actions/hello-world-javascript-action@v1.1
with:
  who-to-greet: 'Mona the Octocat'

test