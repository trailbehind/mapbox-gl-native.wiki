`git pull origin feature/custom-vector-source`

`mkdir include/mbgl/tile`

`mv src/mbgl/tile/tile_id.hpp include/mbgl/tile/tile_id.hpp`

in custom_vector_source_impl make function optional and public

```
optional<Range<uint8_t>> getZoomRange() const final;

optional<Range<uint8_t>> CustomVectorSource::Impl::getZoomRange() const {

  return {{ options.minzoom, options.maxzoom }};

}
```

`git pull origin setcachesize`

`git pull origin download-tile-lists`

`git pull origin eviction`

offline_database.cpp change call to evict() to not take an argument in setMaximumCacheSize

`git pull origin fix/handle-403s`

`git pull origin feature/prioritythead`

make sure this change is in place https://github.com/trailbehind/mapbox-gl-native/commit/eb69ae343015b7643708e93d6303ae901953feb5

`git pull origin feature/fetchtile`

`git pull origin fix/thetilesarenevercoming`

`git pull origin fix/computersourceleak`
`git pull origin fixes-5-23`
