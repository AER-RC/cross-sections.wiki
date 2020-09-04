In repositories that are dependent on `cross-sections` (right now, only [LBLRTM](https://github.com/AER-RC/LBLRTM)), point the `cross-sections` submodule HEAD to the newest release:

```
git clone --recursive git@github.com:AER-RC/LBLRTM.git
cd LBLRTM/cross-sections
git checkout v3.8
git commit -a -m 'updated XS to v3.8'
cd ..
git commit cross-sections 'updated XS submodule'
```