Sample config

```
{
	"recorder": 
	{
                //The component that actually records from each camera. Each day has one recorder for each camera.
		"logLevel": "verbose",
		"segmentLength": 300, //How long each segment is, maximum data that is lost on a restart.
		"breakingTime": "05:00:00" // For future use, if you don't want to split the day at 00:00:00
	},
	"compressor": 
	{
                //Creates the "fast forwards"
		"logLevel": "verbose", 
		"secondsPerFrame": 10, //How many seconds are in between frames.
		"compressions": [
			10,
			20,
			50
		]
	},
	"stapler": 
        { 
                 //Staples together frames into full videos, is run once every day due to a bug (or user error) when restitching already stitched footage in FFMPEG.
		"logLevel": "verbose"
	},
	"scheduler": 
        {
		"logLevel": "verbose",
		"limitRecordingTime": null //Debug setting to manually force day change every N seconds.
	},
	"logLevel": "verbose", //General log level
	"mainFolder": "/bulk/videotest/videos", //Where to store the videos
	"cameras": [ 
                //All cameras are added here
		{
			"id": 1, //This will also be the name of the folder for fotage.
			"name": "Barn Surveillance", // Not currently used
			"url": "rtsp://192.168.123.123:554/s0" // Stream url for RTSP-stream
		},
		{
			"id": 2, 
			"name": "Toilet bowl",
			"url": "rtsp://192.168.123.123:554/s0"
		}
                ...
	]
}
```