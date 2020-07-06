When I tried to install psycopg2 on Mac OS 10.15.x Catalina, I met a following error.

```
ld: library not found for -lssl
clang: error: linker command failed with exit code 1 (use -v to see invocation)
error: command 'gcc' failed with exit status 1
```

How to fix this?

1. Install OpenSSL
```
brew install openssl
```

2. Set the environment variables
(I'm using zsh. So, I add the following to `~/.zshrc`.)
```
export LDFLAGS="-L/usr/local/opt/openssl/lib"
export CPPFLAGS="-I/usr/local/opt/openssl/include"
```

I referenced [here](https://github.com/python-pillow/Pillow/issues/3438#issuecomment-569574685).

_Written by [@hihiboss](https://github.com/hihiboss)_