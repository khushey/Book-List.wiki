#### Memory Cache

##### 1. Map Bitmap against URL

Map in key-value pairs the image-URLs against bitmaps, to see which ones have already been downloaded.

```Java   
private Map<String, Bitmap> cache = Collections.synchronizedMap(
            new LinkedHashMap<String, Bitmap>(10, 1.5f, true));
```

1. A ```LinkedHashMap``` has entries in key insertion order, whereas a HashMap does not. ```LinkedHashMap``` can also maintain its elements in access order meaning the order in which the entries are accessed.

2. AccessOrder = 'true' means that the last - or most recently - entered value will be the first accessed. 
 
3. Collections.synchronizedMap wraps the ```LinkedHashMap```. This helps to externally synchronize the map if multiple threads access a linked hash map concurrently, and at least one of the threads modifies the map structurally.

4. The ```loadFactor``` and ```initialCapacity```:
    An instance of HashMap has two parameters that affect its performance: initial capacity and load factor. The capacity is the number of buckets in the hash table, and the initial capacity is simply the capacity at the time the hash table is created. 
    The load factor is a measure of how full the hash table is allowed to get before its capacity is automatically increased. When the number of entries in the hash table exceeds the product of the load factor and the current capacity, the hash table is rehashed (that is, internal data structures are rebuilt) so that the hash table has approximately twice the number of buckets.
    As a general rule, the default load factor (.75) offers a good tradeoff between time and space costs. Higher values decrease the space overhead but increase the lookup cost (reflected in most of the operations of the HashMap class, including get and put). The expected number of entries in the map and its load factor should be taken into account when setting its initial capacity, so as to minimize the number of rehash operations. 
    If the initial capacity is greater than the maximum number of entries divided by the load factor, no rehash operations will ever occur. In our case, search is limited to 10 entries. The initial capacity is 10, and a loadFactor of 10/1.1 = 9.09. It means that no rehash operations will occur. 
    Default initial capacity of the HashMap takes is 16 and load factor is 0.75f (i.e 75% of current map size). The load factor represents at what level the HashMap capacity should be doubled. For example product of capacity and load factor as 16 * 0.75 = 12. This represents that after storing the 12th key – value pair into the HashMap , its capacity becomes 32.
    
##### 2. Set Limit
Set a limit for cache size, equal to 25% of heap space. If this limit is transgressed, remove entries from the ```linkedHashMap``` until the size is once again with the limit. 

```Java
    public MemoryCache(){
        //use 25%of available heap space.
        setLimit(Runtime.getRuntime().maxMemory()/4);
    }
    
    private void setLimit(long limit){
        this.limit = limit;
    }    
```
#### 3. The ```get(String idURL)``` and ```put(String idURL, Bitmap bitmap)``` methods

The ```get()``` method returns bitmap against URL in the map, and the put method adds a new key-value pair.

#### 4. The ```checkSize()``` method
This ensures that the size of the map is not exceeding the limit set earlier, and begins removing entries if this is the case. 

```Java
    private void checkSize(){
        Iterator<Map.Entry<String, Bitmap>> iterator =
                cache.entrySet().iterator();

        while(size>limit)
        {
            //delete the value that was first put in (oldest value)
            //HashMap is FIFO.
            Map.Entry<String, Bitmap> mapEntry = iterator.next();
            size -= getSizeInBytes(mapEntry.getValue());
            iterator.remove();
        }
    }
    
    private long getSizeInBytes(Bitmap bitmap){
        if(bitmap == null)
            return 0;
        else
            return bitmap.getHeight() * bitmap.getRowBytes();
    }
```

#### 5. The ```clearCache()``` method

It clears the cache (the name of our ```LinkedHashMap```).