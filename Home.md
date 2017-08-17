## Objective Extract all CIL image data including video files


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

### How to download video files

wget http://www.cellimagelibrary.org/videos/7760.flv

wget http://grackle.crbs.ucsd.edu:8080/OmeroWebService/images/7760.raw

Note: 7760.raw needs to be renamed based on its mime type.





