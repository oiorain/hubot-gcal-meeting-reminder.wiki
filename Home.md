## Run hubot with slack locally

```
./bin/hubot --adapter slack
```

## Send changes to Heroku 

```
git commit --allow-empty -m "empty commit"
git push heroku master
```

Make sure your modules are not cached..
```
heroku config:set NODE_MODULES_CACHE=false
```



## Create a patch and publish module

```
npm version patch
npm publish
```