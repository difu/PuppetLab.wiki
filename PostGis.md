# PostGis Tests


```
CREATE USER geodb WITH PASSWORD 'geodb';
grant all privileges on database geodb to geodb;
grant usage on schema geodb to geodb;
```



```
wget https://opendata.dwd.de/climate_environment/REA/COSMO_REA6/hourly/2D/T_2M/T_2M.2D.199501.grb.bz2
bunzip2 *
raster2pgsql -I -C -M T_2M.2D.199501.DayMean.grb -F T_2m | psql -U geodb -d geodb -h localhost

```
