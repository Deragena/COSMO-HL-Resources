# COSMO-HL-Resources

Публичный статический FastDL-каталог для COSMO-HL.

## FastDL URL
`https://deragena.github.io/COSMO-HL-Resources/fastdl/`

В конфигурации GoldSrc-сервера:
```cfg
sv_allowdownload 1
sv_downloadurl "https://deragena.github.io/COSMO-HL-Resources/fastdl"
```

## Структура
- `fastdl/maps/*.bsp`
- `fastdl/models/**`
- `fastdl/sound/**`
- `fastdl/sprites/**`
- `fastdl/gfx/**`
- `fastdl/overviews/**`

FastDL только раздаёт файлы — он не компилирует карты и не создаёт текстуры/модели. Карты должны быть собраны в `.bsp`, модели/звуки/спрайты — в игровых форматах. Не загружайте коммерческие файлы Valve или чужие ресурсы без разрешения. Совместимость HTTP-загрузки Steam HL и Xash3D нужно проверить отдельно.
