#### Lazy Loading Images

1. Inside BookListAdapter's ```getView(...)``` method, since there is yet no image to be displayed in the imageView, the following method is called. 
```Java
imageLoader.displayImage(bookAttList.get(position).getUrlString(),
                    holder.imageView, bookAttList.get(position).getTitle());
```
2. The ```displayImage(...)``` method checks if the image is already download and present in memoryCache. If yes, it is displayed. If not, a place-holder drawable text is displayed, and the image is queued for downloading.

```Java
    public void displayImage(String keyURL, ImageView imageView, String title){
        //Set a place-holder image
        myText = new TextDrawable(title);
        //map URL against imageView
        imageViewStringMap.put(imageView, keyURL);

//        See if the bitmap was downloaded earlier
        Bitmap bitmap = memoryCache.get(keyURL);
//if yes, set image to imageView.
        if(bitmap != null){
            imageView.setImageBitmap(bitmap);
        }
        else{
        //if not, queue photo for downloading
            queuePhoto(keyURL, imageView);
            //set a place holder in the meantime
            imageView.setImageDrawable(myText);
        }
    }
  ```
  3. In the case that the else condition is met, and image needs to be downloaded, the url and imageView are mapped: ```
private Map<ImageView, String> imageViewStringMap = Collections.synchronizedMap(
            new WeakHashMap<ImageView, String>());
            ```
            
This mapping ensures that by the time the image is downloaded, the user has not scrolled. If she has, it will not be displayed. Otherwise, it will. 

```Java
    private void queuePhoto (String url, ImageView imageView){
        PhotoToLoad p = new PhotoToLoad(url, imageView);
        executorService.submit(new PhotosLoader(p));
    }
```
Here ```PhotoToLoad``` is an inner class that holds a string Url and an imageView. Whereas the executorService object in the constructor specifies maximum number of threads to be five. ```executorService = Executors.newFixedThreadPool(5);```

The ```PhotosLoader``` class implements the Runnable interface for multithreading.  Inside its ```run()``` method, first it is checked if the imageView has been scrolled, by checking the value of imageView next to the URL (key) corresponding to which the image has to be downloaded. If yes, nothing happens. If not, we proceed with downloading image. 

Method to check if the user has scrolled to other items.
```Java
    private boolean imageViewReused(PhotoToLoad photoToLoad){
        if(imageViewStringMap.get(photoToLoad.imageView) == null ||  //imageView was never mapped
                imageViewStringMap.get(photoToLoad.imageView) != photoToLoad.url) //imageView is mapped against a different URL now
            return true;
        else
            return false;
    }
  ```
  The run() method:
  
  ```Java
  class PhotosLoader implements Runnable{

        PhotoToLoad photoToLoad;
        Bitmap bitmap;

        public PhotosLoader (PhotoToLoad photoToLoad){
            this.photoToLoad = photoToLoad;
        }

        @Override
        public void run() {
            //return if imageView has replaced: url has changed
            if (imageViewReused(photoToLoad))
                return;
            else
            {
                bitmap = getBitmap(photoToLoad.url);
                memoryCache.put(photoToLoad.url, bitmap);

                if(imageViewReused(photoToLoad)){
                    return;
                }

                BitmapDisplayer bitmapDisplayer = new BitmapDisplayer(bitmap, photoToLoad);
                handler.post(bitmapDisplayer);
            }
        }
    }
  ```
  The ```getBitmap()``` method inside ```run()``` performs two things: first it checks if the image was downloaded and is already saved in phone. If yes, it retrives it. If not, it downloads it. 
  
  ```Java
      private Bitmap getBitmap(String keyURL){

        File file = fileCache.getFile(keyURL);//if image file is already saved in phone, retrieve. Else, return an empty file.

        try {
            Bitmap imgBitmap = BitmapFactory.decodeStream(new FileInputStream(file));

            if(imgBitmap!=null) //was already saved
                return imgBitmap;
            else { //download it.
                imgBitmap = QueryUtils.downloadImage(keyURL, file, memoryCache);
                return imgBitmap;
            }

        } catch (FileNotFoundException e) {
            e.printStackTrace();
            return  null;
        }
    }
```

Once this image is retrieved, the following lines of code from the ```run()``` method execute:
The bitmap and its url are added to the ```LinkedHashMap.```

```Java
memoryCache.put(photoToLoad.url, bitmap);
```
  
After once again performing the check that the imageView has not been scrolled, via 
```Java 
if(imageViewReused(photoToLoad)){
                    return;
                }
```

The ```BitmapDisplayer``` class, which also implements runnable, has its constructor called via:

```Java
BitmapDisplayer bitmapDisplayer = new BitmapDisplayer(bitmap, photoToLoad);
```
The constructor for ```BitmapDisplayer``` has a ```PhotoToLoad``` object (which contains an imageView and a URL), and a bitmap.

```Java
        public PhotosLoader (PhotoToLoad photoToLoad){
            this.photoToLoad = photoToLoad;
        }
```

After this, the final line of the PhotosLoader's run() method is called:
```Java
handler.post(bitmapDisplayer);
```