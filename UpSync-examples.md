## Initialize a local updates repository and sync categories

`upsync.exe sync-categories`

## Sync drivers for windows 10 1803 or later
1. Get all classification that contain "drivers" in the title

`upsync.exe query --classifications --title-filter "driver"`

2. Get all products that contain "windows 10 1803" in the title

`upsync.exe query --products --title-filter "windows 10 1803"`

3. Sync all drivers for windows 10 1803 and later. The IDs were obtained from the commands above.

`upsync.exe sync-updates --classification-filter ebfc1fc5-71a4-4f7b-9aca-3b9a503104a0  --product-filter 8570b1a2-0551-42c8-a3e7-d3783c3d36d4`

4. Sync content for all drivers in "windows 10 1803 and later". Note: The size of this download is very large, further filters can be used to further filter content.

`upsync.exe sync-content --classification-filter ebfc1fc5-71a4-4f7b-9aca-3b9a503104a0  --product-filter 8570b1a2-0551-42c8-a3e7-d3783c3d36d4`

## Serve updates to downstream WSUS servers
1. Assuming the above example was followed, run this command to serve "windows 10 1803 and later" drivers to a downstream WSUS server:

`upsync.exe run-upstream-server --classification-filter ebfc1fc5-71a4-4f7b-9aca-3b9a503104a0 --product-filter 8570b1a2-0551-42c8-a3e7-d3783c3d36d4 --endpoint localhost --port 8080`

2. Configure the WSUS server to get updates from http://<span></span>localhost:8080

## Export a driver to WSUS

1. List all driver updates with "surface firmware" in title

`upsync.exe query --drivers --title-filter "surface firmware"`

2. Export the surface firmware driver from above. Content is not exported, just metadata

`upsync.exe export --drivers --export-file export.cab --id-filter eb30e465-42b7-4cac-bee3-4d4336eb518c`

3. Copy export.cab to a WSUS server

4. On your WSUS server, on an elevated command prompt on WSUS, go to %ProgramFiles%\Update Services\Tools and run

`WsusUtil.exe import export.cab import.log`

5. You can now manage the imported update using regular WSUS tools