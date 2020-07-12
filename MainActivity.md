### Main Activity

A SearchView object listens to user query via setOnClickListener() method, and upon their inputting search text and pressing enter, the onQueryTextSubmit() method of the OnQueryTextListener interface is called. 
```Java
    SearchView.OnQueryTextListener queryTextListener = new SearchView.OnQueryTextListener()  {
...
        @Override
        public boolean onQueryTextSubmit(String query) throws NullPointerException {
            try {
                url = QueryUtils.buildQuery(query);
                searchView.clearFocus();
              
                LoaderManager.getInstance(MainActivity.this)
                            .initLoader(BOOK_LOADER_ID, null, loaderCallbacks).forceLoad();
               
               return true; 

            }
            catch (NullPointerException exception){
                exception.printStackTrace();
            }
            return false;
        }
    };
```
##### Loader Manager
The query is converted to a URL and the loader is started with the help of the LoaderManager(). The LoaderMananger is responsible for creating, re-using and destroying a set of loaders at the appropriate time. Once a reference to a LoaderManager is obtained using ```LoaderManager.getInstance(MainActivity.this)``` , the initLoader() method is used. A LoaderCallbacks interface is implemented in the MainActivity, and passed off as an argument to the initLoader().

If a loader exists, it will be re-used due to the initLoader() method.  If the loader with the given Id does not already exist, it will be created using the onCreateLoader() method inside the LoaderManager.LoaderCallbacks interface. This is a crucial feature of loaders. Say, on rotating a device - and thus restarting the current activity - the same loader will be re-used. Thus, the preference of AsyncTaskLoader over AsyncTask, in which case a new instance would be created, while the last one were still running despite its activity being destroyed. 

```Java
LoaderManager.getInstance(MainActivity.this)
                            .initLoader(BOOK_LOADER_ID, null, loaderCallbacks).forceLoad();
```

Implementing the LoaderManager.LoaderCallbacks interface. 

The onCreateLoader(...) method creates and returns a new loader object. 

```Java
public Loader onCreateLoader(int id, @Nullable Bundle args) throws NullPointerException {
            try {
                bookLoader = new BookLoader(MainActivity.this, url);
                return bookLoader;
            }
            catch ...//Null pointer exception handled
        }

```
This starts the background thread that fetches our data from the API, and once done, the onLoadFinished() method is called.

```Java
public void onLoadFinished(@NonNull Loader<List<BookAttributes>> loader, final List<BookAttributes> data)
                throws NullPointerException {//check why this had to be final?
            //if the data is null, tell the user their query sucked adn they could please rephrase it.
                try
                {
                    if(data.size() == 0)
                        Toast.makeText(MainActivity.this,
                                "No output. Search something else!", Toast.LENGTH_SHORT).show();
                    arrayAdapter = new BookListAdapter(MainActivity.this, data);
                    ListView listView = (ListView) findViewById(R.id.listview);
                    listView.setAdapter(arrayAdapter);
                    listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
                        @Override
                        public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                            Intent intent = new Intent(MainActivity.this, BookListActivity.class);
                            intent.putExtra("readerLink", data.get(position).getWebReaderLink());
                            intent.putExtra("desc", data.get(position).getDescription());
                            startActivity(intent);
                        }
                    });
                    LoaderManager.getInstance(MainActivity.this).destroyLoader(BOOK_LOADER_ID);
                }
                catch (NullPointerException exception){
                    Log.d(TAG, ""+exception.getCause() + "oh man");
                    Toast.makeText(MainActivity.this,
                            "No output. Search something else!", Toast.LENGTH_SHORT).show();
                }
            }
```