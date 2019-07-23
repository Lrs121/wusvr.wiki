## "sync-categories"
Sync categories from an upstream server to a local repository. Must be run before sync'ing updates

    --repo-path    : Directory where to save the result.
                     If not provided, the results are saved in the current directory.
                             
## "sync-updates"
Sync updates metadata from an upstream server to a local repository.

    --repo-path             : Directory where to save the result.
                              If not provided, the results are saved in the current directory.

    --product-filter        : Limit syncs to a list of product IDs, separated by '+'
                              Works on both metadata and content syncs.

    --classification-filter : Limit updates syncs to a list of classification IDs, separated by '+'

## "sync-content"
Sync's update content (files). You must sync metadata for an update using 'sync-updates' before content can be sync'ed for it.

    --repo-path             : Directory where to save the result.
                              If not provided, the results are saved in the current directory.

    --product-filter        : Limit syncs to a list of product IDs, separated by '+'

    --classification-filter : Limit updates syncs to a list of classification IDs, separated by '+'
    
    --id-filter             : Limit content sync to just files belonging to ids in this list.
                              '+' separated list of ids (GUID)

    --title-filter          : Limit content sync to just updates that match this title (partial match).
                              
## "query":
Query updates, classifications, products, etc. in a local repository.

    --repo-path             : Query updates from the repo located at this path.
                              If not provided, the current directory is assumed.

    --products              : Limit the query to products metadata

    --classifications       : Limit the query to classifications

    --detectoids            : Limit the query to detectoids

    --configuration         : Print server configuration.

    --updates               : Limit the action to just update metadata (drivers or software updates)
    
    --drivers               : Limit the query to drivers

    --product-filter        : Filter by a list of product IDs, separated by '+'
                              
    --classification-filter : Filter by a list of classification IDs, separated by '+'

    --id-filter             : Filter to a list of update IDs, separated by '+'

    --title-filter          : Further filter to updates, categories, classifications or detectoids that match the
                              title (partial match)

    --skip-superseded       : Filter out updates that have been superseded.

    --count-only            : Count matched updates but do not display update information

    --extended-metadata     : Query extended update metadata

    --first                 : Display first x updates only
                        
## "export"
Export updates from a local repository (for importing in a WSUS instance)

    --repo-path            : The repository to export from.
                             If not provided, the current directory is assumed. 
    
    --export-file           : The file to export updates to. You can use wusutil.exe on a WSUS server to import updates
                              from this file.
                        
    --drivers               : Only export drivers. If not specified, all updates types are exported.

    --product-filter        : Filter by a list of product IDs, separated by '+'
                              
    --classification-filter : Filter by a list of classification IDs, separated by '+'

    --id-filter             : Filter to a list of update IDs, separated by '+'

    --title-filter          : Export updates that match this title

## "run-upstream-server"
Run an upstream update server. Serves updates to downstream WSUS servers.

    --repo-path             : The repository to serve updates from
                              If not provided, the current directory is assumed. 

    --endpoint              : The host name or IP address to bind to.
                              If not provided, localhost is used.

    --port                  : The port to bind the server to.
                              If not provided, defaults to 32150

    --product-filter        : Filter updates served by a list of product IDs, separated by '+'
                              
    --classification-filter : Filter updates served by a list of classification IDs, separated by '+'

    --id-filter             : Filter updates served to a list of update IDs, separated by '+'

    --title-filter          : Serve only updates that match this title

    
## "init"
Initializes a local repository or updates settings for an existing repository.

    --repo-path             : Directory where to initialize a new updates repository.
                              If not provided, the repository is initialized in the current directory.

    --account-name          : Account name to use when authenticating with the upstream server.
                              If not provided, a random GUID is used.
                              The official Microsoft upstream server allows any account name.
    
    --account-guid          : Account GUID to use when authenticating with the upstream server.
                              If not provided, a random GUID is used.
                              The official Microsoft upstream server allows any account GUID.
                              
## "delete"
Delete a local repository

    --repo-path             : The path to the updates repository to delete.
                              If not provided, the current directory is assumed.

