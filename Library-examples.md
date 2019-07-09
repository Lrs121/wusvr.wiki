### Cache metadata locally to enable delta syncs
```
// Create a repository for updates in the current directory
var localRepository = FileSystemRepository.Init(Environment.CurrentDirectory, Endpoint.Default.URI);

var server = new UpstreamServerClient(localRepository);
var categories = await server.GetCategories();

// Save the categories retrieved
localRepository.MergeQueryResult(categories);
```

### Use cached data in queries
```
// Open an existing repository
var localRepository = FileSystemRepository.Open(Environment.CurrentDirectory);

// Create a client with cached configuration data from the local repository
var server = new UpstreamServerClient(localRepository);

// Query categories, using cached values as a baseline to speed up the operation
var categories = await server.GetCategories();
```

### Export select updates to a WSUS compatible format:
```
// Open a repository that was previously sync'ed with the desired updates
var localRepo = FileSystemRepository.Open(Environment.CurrentDirectory);

// Export all updates that have "Surface firmware" in their title to a WSUS compatible format
localRepo.Export(
    new RepositoryFilter() { TitleFilter = "Surface firmware" },
    "export.cab",
    RepoExportFormat.WSUS_2016);
```

### Download update content

```
// Open a repository that was previously sync'ed with the desired updates
var localRepo = FileSystemRepository.Open(Environment.CurrentDirectory);

// Get all the updates that have downloadable content
var updatesWithContent = localRepo.GetUpdates(UpdateRetrievalMode.Basic).OfType<IUpdateWithFiles>();
if (updatesWithContent.Count() > 0)
{
    // Get update extended metadata for the first update
    var updateToDownload = localRepo.GetUpdate(
        (updatesWithContent.First() as Update).Identity,
        UpdateRetrievalMode.Extended);

    // Download the first update that has content
    localRepo.DownloadUpdateContent(updateToDownload as IUpdateWithFiles);
}
```