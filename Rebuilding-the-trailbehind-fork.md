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

