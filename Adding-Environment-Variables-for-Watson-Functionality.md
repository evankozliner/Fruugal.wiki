## Why environment variables?

In order to prevent random people on Github from seeing our Watson password we need to set local environment variables with the various password to its API.

## OK, how do I set them up?

Note: This will work on Linux and OSX

1. Open `~/.bash_profile` in an editor of your choice (if the file `~/.bash_profile` doesn't already exist, create it)

2. Type the following lines into it:

```bash

export WATSON_KEY="watson-key-i-give-you"
export NLC_ULR="watson-nlc-key-i-give-you"
export NLC_USERNAME="watson-nlc-username-i-give-you"
export NLC_PASSWORD="watson-nlc-pass-i-give-you"

```

I will send a message on the slack with the actual environment variable names so make sure you're on the slack channel!

*Remember, there cannot be a space between the quotation and the equals sign or the variable name! This has tripped me up at least 10*e^100000 times*

3. Save the file

4. Run `source ~/.bash_profile` in a terminal

5. Run the app and be sure it works!

Currently there are only 4 environment variables we need to set, but as we use more services and need more passwords there will be more. 