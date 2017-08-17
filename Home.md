### Database access

jdbc:postgresql://postgres.crbs.ucsd.edu/cil_v2

username: ccdbd_dev


### SQL for retrieving video files:
```
select replace(image_id,'CIL_', '') as image_id from cil_data_type 
where is_public = true and is_video = true
```
### SQL for retrieving image files:
```
select replace(image_id,'CIL_', '') as image_id from cil_data_type 
where is_public = true and is_video = false
```

