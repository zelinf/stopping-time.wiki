Some configuration files and the deployment script is missing from this repo,
as they contain sensitive data.

You need to create
+ `config/config.dev.json` for devlopment
+ `config/config.prod.json` for production
(relative to project root directory)
Example:
```json
{
  "ip": "127.0.0.1",
  "port": 8080
}
```

Sample deployment script:
```sh
#!/bin/sh

set -e

rm -rf dist
mkdir dist
mkdir dist/static

# build client
cd client
rm -rf build/*
npm run build
cp -r build/* ../dist/static
cd ..

# build server
cd server
stack build --flag stopping-time-server:production
cp $(stack path --local-install-root)/bin/server ../dist
cd ..

# copy to remote server
rsync -av dist/ root@[YOUR_SERVER_IP]:~/stopping-time
```