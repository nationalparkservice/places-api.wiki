```
---api database 
UPDATE way_tags 
SET    v = 'nps:buildings' 
WHERE  k = 'source' 
       AND v = 'nps:fmss_buildings'; 

UPDATE relations_tags 
SET    v = 'nps:buildings' 
WHERE  k = 'source' 
       AND v = 'nps:fmss_buildings'; 

---pgs database 
UPDATE ways 
SET    tags = delete(tags, 'source') 
              ||( 'source=>nps:buildings' :: hstore ) 
WHERE  tags -> 'source' = 'nps:fmss_buildings'; 

UPDATE relations 
SET    tags = Delete(tags, 'source') 
              ||( 'source=>nps:buildings' :: hstore ) 
WHERE  tags -> 'source' = 'nps:fmss_buildings';
```