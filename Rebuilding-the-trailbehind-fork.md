# 3.5
```
git pull origin custom-vector-source-merge-master-7-7-2017
git pull origin setcachesize
git pull origin download-tile-lists
git pull origin eviction

git pull origin handle403s

git pull origin prioritythread-07-10

git pull origin fetchtile-07-10

```

# 4.8
```
git checkout ios-v4.8.0
git merge 4.x-gaia-tile-list-download
git merge 4.x-gaia-fetch-tile

#4.x-gaia-403-as-404
git cherry-pick d45fa43e6e99a9db73ffc9dd7452b60337e717e6  
#4.x-gaia-set-cache-size
git cherry-pick b3cc1c29a0673a411777f00297687398e37c0732
git cherry-pick 4.x-gaia-offline-mode

git merge 4.x-offlinetiles
resolve merge conflict

git merge dont-overzoom-custom-source

# always use vendored optional, fixes build error with xcode 10.2
git cherry-pick 3b5986e0092a3e909f2621699f67961aacd0cb8e

# fix error about type in a loop
git cherry-pick 8faee2554692ae13da5fbb68d3eef2ebb09a0c86
```