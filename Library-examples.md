### Cache metadata locally to enable delta syncs
```
var server = new UpstreamServerClient(Endpoint.Default);
var categories = await server.GetCategories();

// Create a repository for updates in the current directory
var localRepository = Repository.FromDirectory(Environment.CurrentDirectory);

// Save the categories retrieved
localRepository.MergeQueryResult(categories);

// Optionally, cache the access token and server configuration as well
localRepository.CacheAccessToken(server.AccessToken);
localRepository.CacheServiceConfiguration(server.ConfigData);
```

### Use cached data in queries
```
var localRepository = Repository.FromDirectory(Environment.CurrentDirectory);

// Create a client with cached configuration data
var server = new UpstreamServerClient(
                Endpoint.Default,
                localRepository.GetServiceConfiguration(),
                localRepository.GetAccessToken());

// Query categories, using cached values as a baseline to speed up the operation
var categories = await server.GetCategories(localRepository.Categories);
```

### Export select updates to a WSUS compatible format:
```
// Open a repository that was previously sync'ed with the desired updates
var localRepo = Repository.FromDirectory(
                    Environment.CurrentDirectory,
                    Repository.RepositoryOpenMode.OpenExisting);

// Gather all driver updates that have "Surface firmware" in their title
string[] surfaceKeywords = new string[] { "Surface firmware" };
var updatesToExport = new List<MicrosoftUpdate>();
updatesToExport.AddRange(localRepo.Updates.Drivers.Where(driver => driver.MatchTitle(surfaceKeywords)));

// Export to a WSUS compatible format
localRepo.Export(updatesToExport, "export.cab", Repository.ExportFormat.WSUS_2016);
```

### Download update content

```
// Open a repository that was previously sync'ed with the desired updates
var localRepo = Repository.FromDirectory(
                    Environment.CurrentDirectory,
                    Repository.RepositoryOpenMode.OpenExisting);

// Get all the updates that have downloadable content
var updatesWithContent = localRepo.Updates.Updates.Values.OfType<IUpdateWithFiles();
if (updatesWithContent.Count() > 0)
{
    // Download the first update that has content
    localRepo.DownloadUpdateContent(updatesWithContent.First());
}
```