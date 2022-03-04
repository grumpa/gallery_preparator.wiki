How to use myself :)
====================

1. You have a directory in which are subdirectories containing photos
2. You want to have similar directory prepared as web photo gallery
3. Create destination directory
4. Run gallery_preparator
5. Step by step provide asked data:
    - source directory
    - subdirectory you want to process
    - target directory
    - name for gallery
    - description text for gallery (optional)
    - wanted size of picture
    - wanted size of thumbnail
    - ...
6. Next cycle some data are prefilled (source and destination).
7. After all you get target directory with this structure:

```
/path/target_dir/timestamp-slug_gallery_name/gallery.yml
/path/target_dir/timestamp-slug_gallery_name/img0001.jpg
/path/target_dir/timestamp-slug_gallery_name/img0002.jpg
/path/target_dir/timestamp-slug_gallery_name/img0003.jpg
/path/target_dir/timestamp-slug_gallery_name/img0004.jpg
/path/target_dir/timestamp-slug_gallery_name/thumb/img0001.jpg
/path/target_dir/timestamp-slug_gallery_name/thumb/img0002.jpg
/path/target_dir/timestamp-slug_gallery_name/thumb/img0003.jpg
/path/target_dir/timestamp-slug_gallery_name/thumb/img0004.jpg
```
Your gallery is prepared. Use it in your web application.
gallery.yml contains metadata of gallery (name, description, date of creation,...)
