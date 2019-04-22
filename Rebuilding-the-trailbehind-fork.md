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

# 4.10
```
git cherry-pick d0d992e436836307d6775c6e648187f3272de13c  # tb/4.x-gaia-tile-list-download
#resolve a 1 line merge conflict in project file, choose both
git cherry-pick 110589b47fa92750aea3eb6b8a1648f5c2db7331 # tb/4.x-gaia-fetch-tile
git cherry-pick d45fa43e6e99a9db73ffc9dd7452b60337e717e6 # tb/4.x-gaia-403-as-404
git cherry-pick b3cc1c29a0673a411777f00297687398e37c0732 # tb/4.x-gaia-set-cache-size
git cherry-pick 32d21e6e97b6e96b15c1d112385c9f5c41a5d478 # tb/4.x-gaia-offline-mode
git cherry-pick dcd9c67000e3bf54f9fc05551ebe80cb84e62e3d # tb/dont-overzoom-custom-source
git merge tb/4.x-offlinetiles
# Resolve 50+ merge conflicts in ~20 files.
```