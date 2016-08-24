## Run hubot with slack locally

```
./bin/hubot --adapter slack
```

## Send changes to Heroku 

```
git commit --allow-empty -m "empty commit"
git push heroku master
need heroku restart -a app_name ?
```

## Create a patch and publish module

```
npm version patch
npm publish
```