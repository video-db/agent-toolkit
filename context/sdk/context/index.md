# VideoDB Python SDK

The VideoDB Python SDK is a Python library for interacting with the [VideoDB]([https://videodb.io](https://videodb.io))
Generate API keys at [https://console.videodb.io](https://console.videodb.io)

## The Following are submodules of the VideoDB Python SDK:

## VideoDB python module metadata

About information for videodb sdk

## Default Module videodb (from videodb import class, func)

### videodb.connect(api_key: str | None = None, session_token: str | None = None, base_url: str | None = 'https://api.videodb.io', log_level: int | None = 20, \*\*kwargs) → [Connection](#videodb.client.Connection)

A client for interacting with a videodb via REST API

* **Parameters:**
  * **api_key** (*str*) – The api key to use for authentication
  * **session_token** (*str*) – The session token to use for authentication (alternative to api_key)
  * **base_url** (*str*) – (optional) The base url to use for the api
  * **log_level** (*int*) – (optional) The log level to use for the logger
* **Returns:**
  A connection object
* **Return type:**
  [videodb.client.Connection](#videodb.client.Connection)

### videodb.play_stream(url: str)

Play a stream url in the browser/ notebook

* **Parameters:**
  **url** (*str*) – The url of the stream
* **Returns:**
  The player url if the stream is opened in the browser or the iframe if the stream is opened in the notebook

### *class* videodb.VideodbError(message: str = 'An error occurred', cause=None)

Base class for all videodb exceptions.

### *class* videodb.AuthenticationError(message, response=None)

Raised when authentication is required or failed.

### *class* videodb.InvalidRequestError(message, response=None)

Raised when a request is invalid.

### *class* videodb.SearchError(message)

Raised when a search is invalid.

#### videodb.VIDEO_DB_API

### *class* videodb.IndexType

#### scene *= 'scene'*

#### spoken_word *= 'spoken_word'*

### *class* videodb.MediaType(value)

An enumeration.

#### audio *= 'audio'*

#### image *= 'image'*

#### video *= 'video'*

### *class* videodb.SearchType

#### keyword *= 'keyword'*

#### semantic *= 'semantic'*

### *class* videodb.SceneExtractionType

#### shot_based *= 'shot'*

#### time_based *= 'time'*

#### transcript *= 'transcript'*

### *class* videodb.Segmenter

#### sentence *= 'sentence'*

#### time *= 'time'*

#### word *= 'word'*

### *class* videodb.SubtitleAlignment

#### bottom_center *= 2*

#### bottom_left *= 1*

#### bottom_right *= 3*

#### middle_center *= 10*

#### middle_left *= 9*

#### middle_right *= 11*

#### top_center *= 6*

#### top_left *= 5*

#### top_right *= 7*

### *class* videodb.SubtitleBorderStyle

#### no_border *= 1*

#### opaque_box *= 3*

#### outline *= 4*

### *class* videodb.SubtitleStyle(font_name: str = 'Arial', font_size: float = 18, primary_colour: str = '&H00FFFFFF', secondary_colour: str = '&H000000FF', outline_colour: str = '&H00000000', back_colour: str = '&H00000000', bold: bool = False, italic: bool = False, underline: bool = False, strike_out: bool = False, scale_x: float = 1.0, scale_y: float = 1.0, spacing: float = 0, angle: float = 0, border_style: int = 4, outline: float = 1.0, shadow: float = 0.0, alignment: int = 2, margin_l: int = 10, margin_r: int = 10, margin_v: int = 10)

### *class* videodb.TextStyle(fontsize: int = 24, fontcolor: str = 'black', fontcolor_expr: str = '', alpha: float = 1.0, font: str = 'Sans', box: bool = True, boxcolor: str = 'white', boxborderw: str = '10', boxw: int = 0, boxh: int = 0, line_spacing: int = 0, text_align: str = 'T', y_align: str = 'text', borderw: int = 0, bordercolor: str = 'black', expansion: str = 'normal', basetime: int = 0, fix_bounds: bool = False, text_shaping: bool = True, shadowcolor: str = 'black', shadowx: int = 0, shadowy: int = 0, tabsize: int = 4, x: str | int = '(main_w-text_w)/2', y: str | int = '(main_h-text_h)/2')

## Module : videodb.client (from videodb.client import class, func)

### *class* videodb.client.Connection(api_key: str | None = None, session_token: str | None = None, base_url: str | None = None, \*\*kwargs)

Bases: `HttpClient`

Connection class to interact with the VideoDB

#### \_\_init_\_(api_key: str | None = None, session_token: str | None = None, base_url: str | None = None, \*\*kwargs) → [Connection](#videodb.client.Connection)

Initializes a new instance of the Connection class with specified API credentials.

Note: Users should not initialize this class directly.
Instead use [`videodb.connect()`](#videodb.connect)

* **Parameters:**
  * **api_key** (*str*) – API key for authentication
  * **session_token** (*str*) – Session token for authentication (alternative to api_key)
  * **base_url** (*str*) – Base URL of the VideoDB API
* **Raises:**
  **ValueError** – If neither API key nor session token is provided
* **Returns:**
  [`Connection`](#videodb.client.Connection) object, to interact with the VideoDB
* **Return type:**
  [`videodb.client.Connection`](#videodb.client.Connection)

#### check_usage() → dict

Check the usage.

* **Returns:**
  Usage data
* **Return type:**
  dict

#### connect_websocket(collection_id: str = 'default') → [WebSocketConnection](#videodb.websocket_client.WebSocketConnection)

Connect to the VideoDB WebSocket service.

* **Parameters:**
  **collection_id** (*str*) – ID of the collection (default: “default”)
* **Returns:**
  `WebSocketConnection` object
* **Return type:**
  [`videodb.websocket_client.WebSocketConnection`](#videodb.websocket_client.WebSocketConnection)

#### create_capture_session(end_user_id: str, collection_id: str = 'default', callback_url: str | None = None, ws_connection_id: str | None = None, metadata: dict | None = None) → [CaptureSession](#videodb.capture_session.CaptureSession)

Create a capture session.

* **Parameters:**
  * **end_user_id** (*str*) – ID of the end user
  * **collection_id** (*str*) – ID of the collection (default: “default”)
  * **callback_url** (*str*) – URL to receive callback (optional)
  * **ws_connection_id** (*str*) – WebSocket connection ID (optional)
  * **metadata** (*dict*) – Custom metadata (optional)
* **Returns:**
  `CaptureSession` object
* **Return type:**
  [`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)

#### create_collection(name: str, description: str, is_public: bool = False) → [Collection](#videodb.collection.Collection)

Create a new collection.

* **Parameters:**
  * **name** (*str*) – Name of the collection
  * **description** (*str*) – Description of the collection
  * **is_public** (*bool*) – Make collection public (optional, default: False)
* **Returns:**
  `Collection` object
* **Return type:**
  [`videodb.collection.Collection`](#videodb.collection.Collection)

#### create_event(event_prompt: str, label: str)

Create an rtstream event.

* **Parameters:**
  * **event_prompt** (*str*) – Prompt for the event
  * **label** (*str*) – Label for the event
* **Returns:**
  Event ID
* **Return type:**
  str

#### create_sandbox(tier: str | None = None, name: str | None = None, callback_url: str | None = None, model_categories: List[str] | None = None, models: List[str] | None = None) → Sandbox

Create a new sandbox (GPU compute pool).

* **Parameters:**
  * **tier** (*str*) – Sandbox tier — “small” or “medium” (default: “medium”)
  * **name** (*str*) – Human-readable name (auto-generated if not provided)
  * **callback_url** (*str*) – URL to receive sandbox lifecycle webhooks
  * **model_categories** (*list* *[**str* *]*) – Model categories to prepare for this sandbox, e.g. `["vlm", "speech_to_text"]` (optional)
  * **models** (*list* *[**str* *]*) – Specific model names to prepare for this sandbox, e.g. `["Qwen/Qwen3-4B"]` (optional). With neither `models` nor `model_categories`, the tier’s default models are prepared.
* **Returns:**
  `Sandbox` object in provisioning state
* **Return type:**
  `videodb.sandbox.Sandbox`

#### create_voice_clone(ref_audio_id: str, name: str | None = None, description: str | None = None, ref_text: str | None = None, language: str | None = None, collection_id: str | None = None) → VoiceClone

Create a reusable voice clone from an existing audio asset.

* **Parameters:**
  * **ref_audio_id** (*str*) – Source audio ID to use as the voice reference.
  * **name** (*str*) – Human-readable name (optional).
  * **description** (*str*) – Description (optional).
  * **ref_text** (*str*) – Text spoken in the reference audio (optional).
  * **language** (*str*) – Language code, e.g. `"en"` (optional).
  * **collection_id** (*str*) – Collection associated with the source audio (optional).
* **Returns:**
  `VoiceClone` object.
* **Return type:**
  `videodb.voice_clone.VoiceClone`

#### delete_voice_clone(voice_clone_id: str) → None

Delete a voice clone by ID.

#### download(stream_link: str, name: str) → dict

Download a file from a stream link.

* **Parameters:**
  * **stream_link** – URL of the stream to download
  * **name** – Name to save the downloaded file as
* **Returns:**
  Download response data
* **Return type:**
  dict

#### generate_client_token(expires_in: int = 86400, user_id: str | None = None) → str

Generate a client token for capture operations.

* **Parameters:**
  * **expires_in** (*int*) – Expiration time in seconds (default: 86400)
  * **user_id** (*str*) – Owning user identity for capture and recovery.
* **Returns:**
  Client token string
* **Return type:**
  str

#### generate_recorder_token(collection_id: str, user_id: str, expires_in: int = 3600) → dict

Issue fresh collection-bound authorization from a trusted backend.

Returns native keys `token` and `collectionId`. Do not cache recovery
tokens or expose an API key to desktop clients.

#### get_async_response(id: str) → dict

Get the details of an async response.

* **Parameters:**
  **id** (*str*) – ID of the async response
* **Returns:**
  Details of the async response
* **Return type:**
  dict

#### get_capture_session(session_id: str, collection_id: str = 'default') → [CaptureSession](#videodb.capture_session.CaptureSession)

Get a capture session by its ID.

* **Parameters:**
  * **session_id** (*str*) – ID of the capture session
  * **collection_id** (*str*) – ID of the collection (default: “default”)
* **Returns:**
  `CaptureSession` object
* **Return type:**
  [`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)

#### get_collection(collection_id: str | None = 'default') → [Collection](#videodb.collection.Collection)

Get a collection object by its ID.

* **Parameters:**
  **collection_id** (*str*) – ID of the collection (optional, default: “default”)
* **Returns:**
  `Collection` object
* **Return type:**
  [`videodb.collection.Collection`](#videodb.collection.Collection)

#### get_collections() → List[[Collection](#videodb.collection.Collection)]

Get a list of all collections.

* **Returns:**
  List of `Collection` objects
* **Return type:**
  list[[`videodb.collection.Collection`](#videodb.collection.Collection)]

#### get_generation_models() → dict

Get the generation models available to this account.

* **Returns:**
  `{"image": [...], "video": [...], "voices": [{"name", "description"}, ...]}`
* **Return type:**
  dict

#### get_invoices() → List[dict]

Get a list of all invoices.

* **Returns:**
  List of invoices
* **Return type:**
  list[dict]

#### get_job_status(job_id: str) → dict

Get status/details for a self-inference generation job.

This preserves and normalizes the job response wrapper instead of using
the standard SDK response parser, because callers need the top-level
job status while polling.

* **Parameters:**
  **job_id** (*str*) – ID of the generation job
* **Returns:**
  Normalized job response with success, status, data, message
* **Return type:**
  dict

#### get_meeting(meeting_id: str) → Meeting

Get a meeting by its ID.

* **Parameters:**
  **meeting_id** (*str*) – ID of the meeting
* **Returns:**
  `Meeting` object
* **Return type:**
  `videodb.meeting.Meeting`

#### get_sandbox(sandbox_id: str) → Sandbox

Get a sandbox by ID.

* **Parameters:**
  **sandbox_id** (*str*) – The sandbox ID
* **Returns:**
  `Sandbox` object
* **Return type:**
  `videodb.sandbox.Sandbox`

#### get_transcode_details(job_id: str) → dict

Get the details of a transcode job.

* **Parameters:**
  **job_id** (*str*) – ID of the transcode job
* **Returns:**
  Details of the transcode job
* **Return type:**
  dict

#### get_voice_clone(voice_clone_id: str) → VoiceClone

Get a voice clone by ID.

#### list_capture_sessions(collection_id: str = 'default', status: str | None = None) → list[[CaptureSession](#videodb.capture_session.CaptureSession)]

List capture sessions.

* **Parameters:**
  * **collection_id** (*str*) – ID of the collection (default: “default”)
  * **status** (*str*) – Filter sessions by status (optional)
* **Returns:**
  List of `CaptureSession` objects
* **Return type:**
  list[[`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)]

#### list_events()

List all rtstream events.

* **Returns:**
  List of events
* **Return type:**
  list[dict]

#### list_sandboxes(status: str | None = None, page: int = 1, page_size: int = 20) → List[Sandbox]

List all sandboxes, optionally filtered by status.

* **Parameters:**
  * **status** (*str*) – Filter by sandbox status (optional)
  * **page** (*int*) – Page number (default: 1)
  * **page_size** (*int*) – Sandboxes per page (default: 20, maximum: 100)
* **Returns:**
  List of `Sandbox` objects
* **Return type:**
  list[`videodb.sandbox.Sandbox`]

#### list_voice_clones(page: int = 1, page_size: int = 20, language: str | None = None) → List[VoiceClone]

List voice clones for the current user.

#### record_meeting(meeting_url: str, bot_name: str | None = None, bot_image_url: str | None = None, meeting_title: str | None = None, callback_url: str | None = None, callback_data: dict | None = None, time_zone: str = 'UTC') → Meeting

Record a meeting and upload it to the default collection.

* **Parameters:**
  * **meeting_url** (*str*) – Meeting url
  * **bot_name** (*str*) – Name of the recorder bot
  * **bot_image_url** (*str*) – URL of the recorder bot image
  * **meeting_title** (*str*) – Name of the meeting
  * **callback_url** (*str*) – URL to receive callback once recording is done
  * **callback_data** (*dict*) – Data to be sent in the callback (optional)
  * **time_zone** (*str*) – Time zone for the meeting (default `UTC`)
* **Returns:**
  `Meeting` object representing the recording bot
* **Return type:**
  `videodb.meeting.Meeting`

#### transcode(source: str, callback_url: str, mode: TranscodeMode = 'economy', video_config: VideoConfig = VideoConfig(resolution=None, quality=23, framerate=None, aspect_ratio=None, resize_mode='crop'), audio_config: AudioConfig = AudioConfig(mute=False)) → None

Transcode the video

* **Parameters:**
  * **source** (*str*) – URL of the video to transcode, preferably a downloadable URL
  * **callback_url** (*str*) – URL to receive the callback
  * **mode** (*TranscodeMode*) – Mode of the transcoding
  * **video_config** (*VideoConfig*) – Video configuration (optional)
  * **audio_config** (*AudioConfig*) – Audio configuration (optional)
* **Returns:**
  Transcode job ID
* **Return type:**
  str

#### update_collection(id: str, name: str, description: str) → [Collection](#videodb.collection.Collection)

Update an existing collection.

* **Parameters:**
  * **id** (*str*) – ID of the collection
  * **name** (*str*) – Name of the collection
  * **description** (*str*) – Description of the collection
* **Returns:**
  `Collection` object
* **Return type:**
  [`videodb.collection.Collection`](#videodb.collection.Collection)

#### upload(source: str | None = None, media_type: str | None = None, name: str | None = None, description: str | None = None, callback_url: str | None = None, file_path: str | None = None, url: str | None = None) → [Video](#videodb.video.Video) | [Audio](#videodb.audio.Audio) | [Image](#videodb.image.Image) | None

Upload a file.

* **Parameters:**
  * **source** (*str*) – Local path or URL of the file to upload (optional)
  * **media_type** ([*MediaType*](#videodb.MediaType)) – MediaType object (optional)
  * **name** (*str*) – Name of the file (optional)
  * **description** (*str*) – Description of the file (optional)
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **file_path** (*str*) – Path to the file to upload (optional)
  * **url** (*str*) – URL of the file to upload (optional)
* **Returns:**
  `Video`, or `Audio`, or `Image` object
* **Return type:**
  Union[ [`videodb.video.Video`](#videodb.video.Video), [`videodb.audio.Audio`](#videodb.audio.Audio), [`videodb.image.Image`](#videodb.image.Image)]

#### wait_for_job(job_id: str, timeout: int = 600, interval: int = 5, result_type: str | None = None)

Poll a self-inference generation job until completion.

* **Parameters:**
  * **job_id** (*str*) – ID of the generation job
  * **timeout** (*int*) – Maximum seconds to wait
  * **interval** (*int*) – Seconds between polls
  * **result_type** (*str*) – Optional expected result type, “audio” or “image”
* **Returns:**
  Generated SDK asset or final job data

#### youtube_search(query: str, result_threshold: int | None = 10, duration: str = 'medium') → List[dict]

Search for a query on YouTube.

* **Parameters:**
  * **query** (*str*) – Query to search for
  * **result_threshold** (*int*) – Number of results to return (optional)
  * **duration** (*str*) – Duration of the video (optional)
* **Returns:**
  List of YouTube search results
* **Return type:**
  List[dict]

## Module : videodb.collection (from videodb.collection import class, func)

### *class* videodb.collection.Collection(\_connection, id: str, name: str | None = None, description: str | None = None, is_public: bool = False)

Bases: `object`

Collection class to interact with the Collection.

Note: Users should not initialize this class directly.
Instead use [`Connection.get_collection()`](#videodb.client.Connection.get_collection)

#### \_\_init_\_(\_connection, id: str, name: str | None = None, description: str | None = None, is_public: bool = False)

#### aggregate(index_name: str | None = None, filter: List | Dict | None = None, group_by: str | None = None, metric: str = 'count', limit: int = 100, sort: str | List[Tuple[str, str]] | None = None, index_id: str | None = None) → Dict | List[Dict]

Run a Search V2 aggregate over this collection’s indexed records.

Use this for counts, facets, and grouped metrics. `aggregate()` is
V2-only and returns the server aggregate payload directly.

* **Parameters:**
  * **index_name** (*str*) – Optional Search V2 index name.
  * **filter** – Optional Search V2 filter.
  * **group_by** (*str*) – Optional field to group by.
  * **metric** (*str*) – Aggregate metric, default `"count"`.
  * **limit** (*int*) – Maximum number of aggregate rows.
  * **sort** – Optional sort field or `[(field, direction)]` list.
  * **index_id** (*str*) – Optional Search V2 index ID.
* **Returns:**
  Aggregate dict/list; dict responses may include `warnings`.

#### ask(question: str, top_k: int = 15, mode: str = 'default', include_sources: bool = False) → AskResponse

Ask a question over this collection’s Search V2 indexes.

`ask()` is Search V2 only; it does not search legacy indexes. If the
server cannot answer from indexed content, warnings are available on
`response.warnings`.

* **Parameters:**
  * **question** (*str*) – Question to answer from the collection.
  * **top_k** (*int*) – Maximum number of source shots to retrieve.
  * **mode** (*str*) – Search mode to use.
  * **include_sources** (*bool*) – Include source shots in the response.
* **Returns:**
  `AskResponse` with `answer`, `sources`, and `warnings`.

#### change_voice(audio_id: str, voice_name: str = 'Default', config: dict | None = None, callback_url: str | None = None) → [Audio](#videodb.audio.Audio)

Re-voice an existing audio with a preset voice, keeping its words, timing and delivery.

Audio up to 30 minutes is supported. The result is saved as a new audio in this collection.

* **Parameters:**
  * **audio_id** (*str*) – ID of the source audio (`a-...`)
  * **voice_name** (*str*) – Preset voice, e.g. `"Aria"` or `"George"`. See `conn.get_generation_models()["voices"]`.
  * **config** (*dict*) – Optional `stability`, `similarity_boost`, `style` (0-1), `use_speaker_boost`, `remove_background_noise`
  * **callback_url** (*str*) – URL to receive the callback (optional)
* **Returns:**
  `Audio` object
* **Return type:**
  [`videodb.audio.Audio`](#videodb.audio.Audio)

#### connect_rtstream(url: str, name: str, media_types: List[str] | None = None, sample_rate: int | None = None, store: bool | None = None, enable_transcript: bool | None = None, ws_connection_id: str | None = None) → [RTStream](#videodb.rtstream.RTStream)

Connect to an rtstream.

* **Parameters:**
  * **url** (*str*) – URL of the rtstream
  * **name** (*str*) – Name of the rtstream
  * **media_types** (*list*) – List of media types to capture (default: [MediaType.video]).
    Valid values: `MediaType.audio`, `MediaType.video`
  * **sample_rate** (*int*) – Sample rate of the rtstream (optional, server default: 30)
  * **store** (*bool*) – Enable recording storage (optional, default: False).
    When True, the stream recording is stored and can be exported via `RTStream.export()`.
  * **enable_transcript** (*bool*) – Enable real-time transcription (optional)
  * **ws_connection_id** (*str*) – WebSocket connection ID for receiving events (optional)
* **Returns:**
  `RTStream` object

#### create_capture_session(end_user_id: str, callback_url: str | None = None, ws_connection_id: str | None = None, metadata: dict | None = None) → [CaptureSession](#videodb.capture_session.CaptureSession)

Create a capture session.

* **Parameters:**
  * **end_user_id** (*str*) – ID of the end user
  * **callback_url** (*str*) – URL to receive callback (optional)
  * **ws_connection_id** (*str*) – WebSocket connection ID (optional)
  * **metadata** (*dict*) – Custom metadata (optional)
* **Returns:**
  `CaptureSession` object
* **Return type:**
  [`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)

#### create_voice_clone(ref_audio_id: str, name: str | None = None, description: str | None = None, ref_text: str | None = None, language: str | None = None) → VoiceClone

Create a reusable voice clone from an audio in this collection.

* **Parameters:**
  * **ref_audio_id** (*str*) – Source audio ID to use as the voice reference.
  * **name** (*str*) – Human-readable name (optional).
  * **description** (*str*) – Description (optional).
  * **ref_text** (*str*) – Text spoken in the reference audio (optional).
  * **language** (*str*) – Language code, e.g. `"en"` (optional).
* **Returns:**
  `VoiceClone` object.
* **Return type:**
  `videodb.voice_clone.VoiceClone`

#### delete() → None

Delete the collection

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_audio(audio_id: str) → None

Delete the audio.

* **Parameters:**
  **audio_id** (*str*) – The id of the audio to be deleted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_image(image_id: str) → None

Delete the image.

* **Parameters:**
  **image_id** (*str*) – The id of the image to be deleted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_video(video_id: str) → None

Delete the video.

* **Parameters:**
  **video_id** (*str*) – The id of the video to be deleted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_voice_clone(voice_clone_id: str) → None

Delete a voice clone by ID.

#### dub_video(video_id: str, language_code: str, callback_url: str | None = None) → [Video](#videodb.video.Video)

Dub a video.

* **Parameters:**
  * **video_id** (*str*) – ID of the video to dub
  * **language_code** (*str*) – Language code to dub the video to.
    Use ISO 639-1 codes (e.g., “en”, “hi”, “fr”) or regional
    variants with underscores (e.g., “en_us”, “en_uk”, “en_au”).
  * **callback_url** (*str*) – URL to receive the callback (optional)
* **Returns:**
  `Video` object
* **Return type:**
  [`videodb.video.Video`](#videodb.video.Video)

#### generate_image(prompt: str, aspect_ratio: Literal['1:1', '9:16', '16:9', '4:3', '3:4'] | None = '1:1', callback_url: str | None = None, model_name: str | None = None, config: dict | None = None, sandbox_id: str | None = None, wait: bool = False, poll_interval: int | None = None, timeout: int = 600) → [Image](#videodb.image.Image) | GenerationJob

Generate an image from a prompt.

* **Parameters:**
  * **prompt** (*str*) – Prompt for the image generation
  * **aspect_ratio** (*str*) – Aspect ratio of the image (optional, hosted models)
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **model_name** (*str*) – Image model, `"default"` or `"nano-banana"` (optional, defaults to `"default"`).
  * **config** (*dict*) – Model-specific options (optional).
  * **sandbox_id** (*str*) – Sandbox for a self-hosted image model (optional). No sandbox image model is available right now.
  * **wait** (*bool*) – If True and the server returns a job, wait for it and return Image.
  * **poll_interval** (*int*) – Force a fixed number of seconds between job polls when wait=True (default: follow the server’s retry_after hint).
  * **timeout** (*int*) – Maximum seconds to wait when wait=True.
* **Returns:**
  `Image` or `GenerationJob`
* **Return type:**
  Union[[`videodb.image.Image`](#videodb.image.Image), `videodb.job.GenerationJob`]

#### generate_music(prompt: str, duration: int = 5, callback_url: str | None = None) → [Audio](#videodb.audio.Audio)

Generate music from a prompt.

* **Parameters:**
  * **prompt** (*str*) – Prompt for the music generation
  * **duration** (*int*) – Duration of the music in seconds
  * **callback_url** (*str*) – URL to receive the callback (optional)
* **Returns:**
  `Audio` object
* **Return type:**
  [`videodb.audio.Audio`](#videodb.audio.Audio)

#### generate_sound_effect(prompt: str, duration: int = 2, config: dict = {}, callback_url: str | None = None) → [Audio](#videodb.audio.Audio)

Generate sound effect from a prompt.

* **Parameters:**
  * **prompt** (*str*) – Prompt for the sound effect generation
  * **duration** (*int*) – Duration of the sound effect in seconds
  * **config** (*dict*) – Configuration for the sound effect generation
  * **callback_url** (*str*) – URL to receive the callback (optional)
* **Returns:**
  `Audio` object
* **Return type:**
  [`videodb.audio.Audio`](#videodb.audio.Audio)

#### generate_text(prompt: str, model_name: str = 'basic', response_type: Literal['text', 'json'] = 'text', wait: bool = True, callback_url: str | None = None, sandbox_id: str | None = None, max_tokens: int | None = None, temperature: float | None = None, model_config: Dict[str, Any] | None = None) → str | dict

Generate text from a prompt using genai offering.

Small prompts are sent inline as JSON. When the serialized request body
approaches the observed gateway limit (~256 KB), the prompt is uploaded
via the collection presigned upload URL and referenced as `prompt_url`
to avoid API Gateway/Lambda payload size limits.

* **Parameters:**
  * **prompt** (*str*) – Prompt for the text generation
  * **model_name** (*str*) – Model name to use (“basic”, “pro”, “ultra”, or a self-hosted model)
  * **response_type** (*str*) – Desired response type (“text” or “json”)
  * **wait** (*bool*) – Wait for the text generation to complete (default: True)
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **sandbox_id** (*str*) – Sandbox ID to use for self-hosted models (optional)
  * **max_tokens** (*int*) – Maximum tokens to generate (optional)
  * **temperature** (*float*) – Sampling temperature (optional)
  * **model_config** (*dict*) – Additional self-hosted model configuration (optional)
* **Returns:**
  Generated text response when wait is True, otherwise the
  asynchronous response data
* **Return type:**
  Union[str, dict]

#### generate_video(prompt: str | None = None, duration: float = 5, callback_url: str | None = None, model: str | None = None, image_url: str | None = None, reference_images: List[str] | None = None, aspect_ratio: str | None = None, resolution: str | None = None, config: HeyGenConfig | Dict[str, Any] | None = None, image_id: str | None = None) → [Video](#videodb.video.Video)

Generate a video with any video model.

Arguments shared by several models are parameters; options specific to one model go
in `config`, e.g. `videodb.HeyGenConfig`, which also lists the allowed values.
[https://docs.videodb.io/api-reference/generation/models/heygen](https://docs.videodb.io/api-reference/generation/models/heygen) has every option.
If a callback URL is provided, the result is sent there asynchronously.

* **Parameters:**
  * **prompt** (*str*) – Text prompt. For `heygen` it is the exact script the avatar speaks.
  * **duration** (*float*) – Duration in seconds, where the model takes one (default model:
    an integer from 5 to 8). `heygen` length follows the script or audio.
  * **callback_url** (*str*) – Optional URL to receive a callback once generation is complete.
  * **model** (*str*) – Model name, e.g. `"default"`, `"seedance"` or `"heygen"`.
    `Connection.get_generation_models()` lists the models your account can use.
  * **image_url** (*str*) – Start frame, or the face photo for `heygen` (public URL).
    For an image already in VideoDB, pass `image_id` instead.
  * **reference_images** (*list* *[**str* *]*) – Consistency images, where the model supports them.
  * **aspect_ratio** (*str*) – Aspect ratio, e.g. `"16:9"` or `"9:16"`.
  * **resolution** (*str*) – Output resolution, e.g. `"720p"`.
  * **config** – Model-specific options: a `videodb.HeyGenConfig` for `heygen`,
    or a plain dict with the same keys.
  * **image_id** (*str*) – ID of an image in VideoDB (`img-...`), used instead of
    `image_url` so you don’t have to host it. Pass one of the two, not both.
* **Returns:**
  A Video object containing the generated video metadata and access details.
* **Return type:**
  [`videodb.video.Video`](#videodb.video.Video)

#### generate_voice(text: str, voice_name: str = 'Default', config: dict = {}, callback_url: str | None = None, model_name: str = 'elevenlabs', sandbox_id: str | None = None, voice_clone_id: str | None = None, clone_voice_id: str | None = None, wait: bool = False, poll_interval: int | None = None, timeout: int = 600) → [Audio](#videodb.audio.Audio) | GenerationJob

Generate voice from text.

* **Parameters:**
  * **text** (*str*) – Text to convert to voice
  * **voice_name** (*str*) – Name of the voice to use
  * **config** (*dict*) – Configuration for the voice generation
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **model_name** (*str*) – Model name. Use `"k2-fsa/OmniVoice"` for OmniVoice.
  * **sandbox_id** (*str*) – ID of the sandbox to route the self-inference job to (optional).
  * **voice_clone_id** (*str*) – ID of a reusable voice clone to use for OmniVoice (optional).
  * **clone_voice_id** (*str*) – Alias for `voice_clone_id` (optional).
  * **wait** (*bool*) – If True, wait for self-inference jobs and return Audio.
  * **poll_interval** (*int*) – Force a fixed number of seconds between job polls when wait=True (default: follow the server’s retry_after hint).
  * **timeout** (*int*) – Maximum seconds to wait when wait=True.
* **Returns:**
  `Audio` or `GenerationJob`
* **Return type:**
  Union[[`videodb.audio.Audio`](#videodb.audio.Audio), `videodb.job.GenerationJob`]

#### get_audio(audio_id: str) → [Audio](#videodb.audio.Audio)

Get an audio by its ID.

* **Parameters:**
  **audio_id** (*str*) – ID of the audio
* **Returns:**
  `Audio` object
* **Return type:**
  [`videodb.audio.Audio`](#videodb.audio.Audio)

#### get_audios() → List[[Audio](#videodb.audio.Audio)]

Get all the audios in the collection.

* **Returns:**
  List of `Audio` objects
* **Return type:**
  List[[`videodb.audio.Audio`](#videodb.audio.Audio)]

#### get_capture_session(session_id: str) → [CaptureSession](#videodb.capture_session.CaptureSession)

Get a capture session by its ID.

* **Parameters:**
  **session_id** (*str*) – ID of the capture session
* **Returns:**
  `CaptureSession` object
* **Return type:**
  [`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)

#### get_image(image_id: str) → [Image](#videodb.image.Image)

Get an image by its ID.

* **Parameters:**
  **image_id** (*str*) – ID of the image
* **Returns:**
  `Image` object
* **Return type:**
  [`videodb.image.Image`](#videodb.image.Image)

#### get_images() → List[[Image](#videodb.image.Image)]

Get all the images in the collection.

* **Returns:**
  List of `Image` objects
* **Return type:**
  List[[`videodb.image.Image`](#videodb.image.Image)]

#### get_meeting(meeting_id: str) → Meeting

Get a meeting by its ID.

* **Parameters:**
  **meeting_id** (*str*) – ID of the meeting
* **Returns:**
  `Meeting` object
* **Return type:**
  `videodb.meeting.Meeting`

#### get_rtstream(id: str) → [RTStream](#videodb.rtstream.RTStream)

Get an rtstream by its ID.

* **Parameters:**
  **id** (*str*) – ID of the rtstream
* **Returns:**
  `RTStream` object
* **Return type:**
  [`videodb.rtstream.RTStream`](#videodb.rtstream.RTStream)

#### get_video(video_id: str) → [Video](#videodb.video.Video)

Get a video by its ID.

* **Parameters:**
  **video_id** (*str*) – ID of the video
* **Returns:**
  `Video` object
* **Return type:**
  [`videodb.video.Video`](#videodb.video.Video)

#### get_videos() → List[[Video](#videodb.video.Video)]

Get all the videos in the collection.

* **Returns:**
  List of `Video` objects
* **Return type:**
  List[[`videodb.video.Video`](#videodb.video.Video)]

#### get_voice_clone(voice_clone_id: str) → VoiceClone

Get a voice clone by ID.

#### legacy_search(query: str, search_type: str | None = 'semantic', index_type: str | None = 'spoken_word', result_threshold: int | None = None, score_threshold: float | None = None, dynamic_score_percentage: float | None = None, filter: List[Dict[str, Any]] = [], sort_docs_on: str | None = None, namespace: str | None = None, scene_index_id: str | None = None, index_id: str | None = None, algorithm: str | None = None, stitch: bool | None = None, rerank: bool | None = None, rerank_params: Dict[str, Any] | None = None, \_skip_warning: bool = False) → [SearchResult](#videodb.search.SearchResult) | [RTStreamSearchResult](#videodb.rtstream.RTStreamSearchResult)

Search this collection using legacy spoken-word, scene, or RTStream indexes.

Use this when you intentionally want older indexes. New applications
should prefer [`search()`](#videodb.collection.Collection.search), [`semantic_search()`](#videodb.collection.Collection.semantic_search), [`query()`](#videodb.collection.Collection.query),
[`aggregate()`](#videodb.collection.Collection.aggregate), or [`ask()`](#videodb.collection.Collection.ask) for Search V2 indexes. Set
`namespace="rtstream"` to search legacy RTStream results. The
`index_id` keyword is accepted as an alias for `scene_index_id`.

Server-provided migration warnings are available on `result.warnings`.

* **Parameters:**
  * **query** (*str*) – Query to search for.
  * **search_type** ([*SearchType*](#videodb.SearchType)) – Legacy search type.
  * **index_type** ([*IndexType*](#videodb.IndexType)) – Legacy index type.
  * **result_threshold** (*int*) – Number of results to return.
  * **score_threshold** (*float*) – Minimum score threshold.
  * **dynamic_score_percentage** (*float*) – Dynamic score percentage.
  * **filter** (*list*) – Legacy metadata filters.
  * **sort_docs_on** (*str*) – Sort docs within each video by `"score"` or `"start"`.
  * **namespace** (*str*) – Search namespace; use `"rtstream"` for RTStream legacy search.
  * **scene_index_id** (*str*) – Filter by a specific scene index.
  * **index_id** (*str*) – Alias for `scene_index_id`.
  * **algorithm** (*str*) – Legacy keyword search algorithm when applicable.
  * **stitch** (*bool*) – Whether legacy search should stitch adjacent results.
  * **rerank** (*bool*) – Whether legacy search should rerank results.
  * **rerank_params** (*dict*) – Legacy reranking parameters.
* **Returns:**
  `SearchResult` with warnings, or `RTStreamSearchResult` for RTStream legacy search.

#### list_capture_sessions(status: str | None = None) → list[[CaptureSession](#videodb.capture_session.CaptureSession)]

List capture sessions.

* **Parameters:**
  **status** (*str*) – Filter sessions by status (optional)
* **Returns:**
  List of `CaptureSession` objects
* **Return type:**
  list[[`videodb.capture_session.CaptureSession`](#videodb.capture_session.CaptureSession)]

#### list_rtstreams(limit: int | None = None, offset: int | None = None, status: str | None = None, name: str | None = None, ordering: str | None = None) → List[[RTStream](#videodb.rtstream.RTStream)]

List all rtstreams in the collection.

* **Parameters:**
  * **limit** (*int*) – Number of rtstreams to return (optional)
  * **offset** (*int*) – Number of rtstreams to skip (optional)
  * **status** (*str*) – Filter by status (optional)
  * **name** (*str*) – Filter by name (optional)
  * **ordering** (*str*) – Order results by field (optional)
* **Returns:**
  List of `RTStream` objects
* **Return type:**
  List[[`videodb.rtstream.RTStream`](#videodb.rtstream.RTStream)]

#### list_voice_clones(page: int = 1, page_size: int = 20, language: str | None = None) → List[VoiceClone]

List user voice clones, optionally filtered by language.

#### make_private()

Make the collection private.

* **Returns:**
  None
* **Return type:**
  None

#### make_public()

Make the collection public.

* **Returns:**
  None
* **Return type:**
  None

#### query(index_name: str | None = None, filter: List | Dict | None = None, limit: int = 100, return_fields: List | Dict | str | None = None, sort: str | List[Tuple[str, str]] | None = None, index_id: str | None = None) → [SearchResult](#videodb.search.SearchResult)

Run a structured Search V2 query for this collection.

`query()` is V2-only and is intended for filtering, sorting, and
retrieving indexed records without natural-language planning.

* **Parameters:**
  * **index_name** (*str*) – Optional Search V2 index name.
  * **filter** – Optional Search V2 filter.
  * **limit** (*int*) – Maximum number of records to return.
  * **return_fields** – Optional fields to include in each result.
  * **sort** – Optional sort field or `[(field, direction)]` list.
  * **index_id** (*str*) – Optional Search V2 index ID.
* **Returns:**
  `SearchResult` with shots and server-provided `warnings`.

#### record_meeting(meeting_url: str, bot_name: str | None = None, bot_image_url: str | None = None, meeting_title: str | None = None, callback_url: str | None = None, callback_data: dict | None = None, time_zone: str = 'UTC') → Meeting

Record a meeting and upload it to this collection.

* **Parameters:**
  * **meeting_url** (*str*) – Meeting url
  * **bot_name** (*str*) – Name of the recorder bot
  * **bot_image_url** (*str*) – URL of the recorder bot image
  * **meeting_title** (*str*) – Name of the meeting
  * **callback_url** (*str*) – URL to receive callback once recording is done
  * **callback_data** (*dict*) – Data to be sent in the callback (optional)
  * **time_zone** (*str*) – Time zone for the meeting (default `UTC`)
* **Returns:**
  `Meeting` object representing the recording bot
* **Return type:**
  `videodb.meeting.Meeting`

#### search(query: str, \*args, config: Dict[str, Any] | None = None, \*\*kwargs) → SearchResponse | [SearchResult](#videodb.search.SearchResult) | [RTStreamSearchResult](#videodb.rtstream.RTStreamSearchResult)

Search this collection using Search V2 by default.

Pass Search V2 options such as `top_k`, `mode`, `return_fields`,
`include_clip`, `session_id`, or `config` for the new search API.
Calls with legacy options such as `search_type`, `index_type`,
`result_threshold`, `scene_index_id`, `index_id`, `stitch`,
`rerank`, or `rerank_params` are routed to [`legacy_search()`](#videodb.collection.Collection.legacy_search).
Do not mix Search V2 and legacy options in one call.

Server-provided warnings are exposed on `response.warnings` and are
emitted as Python `UserWarning` messages.

* **Parameters:**
  * **query** (*str*) – Natural-language search query.
  * **config** (*dict*) – Optional Search V2 request configuration.
* **Returns:**
  `SearchResponse` for Search V2, `SearchResult` for legacy, or `RTStreamSearchResult` for RTStream legacy search.

#### search_title(query) → List[[Video](#videodb.video.Video)]

#### semantic_search(query: str, index_names: List[str] | str | None = None, top_k: int = 10, score_threshold: float | None = None, filter: List | Dict | None = None, return_fields: List | Dict | str | None = None, index_ids: List[str] | str | None = None) → [SearchResult](#videodb.search.SearchResult)

Run direct Search V2 semantic retrieval for this collection.

Use `index_names` or `index_ids` to target semantic indexes. Singular
legacy selectors such as `index_name`/`index_id` are not accepted by
this method.

* **Parameters:**
  * **query** (*str*) – Natural-language query.
  * **index_names** – Optional Search V2 semantic index name or names.
  * **top_k** (*int*) – Maximum number of shots to return.
  * **score_threshold** (*float*) – Optional minimum similarity score.
  * **filter** – Optional Search V2 filter.
  * **return_fields** – Optional metadata fields to include.
  * **index_ids** – Optional Search V2 index ID or IDs.
* **Returns:**
  `SearchResult` with shots and server-provided `warnings`.

#### upload(source: str | None = None, media_type: str | None = None, name: str | None = None, description: str | None = None, callback_url: str | None = None, file_path: str | None = None, url: str | None = None) → [Video](#videodb.video.Video) | [Audio](#videodb.audio.Audio) | [Image](#videodb.image.Image) | None

Upload a file to the collection.

* **Parameters:**
  * **source** (*str*) – Local path or URL of the file to be uploaded
  * **media_type** ([*MediaType*](#videodb.MediaType)) – MediaType object (optional)
  * **name** (*str*) – Name of the file (optional)
  * **description** (*str*) – Description of the file (optional)
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **file_path** (*str*) – Path to the file to be uploaded
  * **url** (*str*) – URL of the file to be uploaded
* **Returns:**
  `Video`, or `Audio`, or `Image` object
* **Return type:**
  Union[ [`videodb.video.Video`](#videodb.video.Video), [`videodb.audio.Audio`](#videodb.audio.Audio), [`videodb.image.Image`](#videodb.image.Image)]

## Module : videodb.video (from videodb.video import class, func)

### *class* videodb.video.Video(\_connection, id: str, collection_id: str, \*\*kwargs)

Bases: `object`

Video class to interact with the Video

* **Variables:**
  * **id** (*str*) – Unique identifier for the video
  * **collection_id** (*str*) – ID of the collection this video belongs to
  * **stream_url** (*str*) – URL to stream the video
  * **player_url** (*str*) – URL to play the video in a player
  * **name** (*str*) – Name of the video file
  * **description** (*str*) – Description of the video
  * **thumbnail_url** (*str*) – URL of the video thumbnail
  * **length** (*float*) – Duration of the video in seconds
  * **transcript** (*list*) – Timestamped transcript segments
  * **transcript_text** (*str*) – Full transcript text
  * **scenes** (*list*) – List of scenes in the video

#### add_subtitle(style: [SubtitleStyle](#videodb.SubtitleStyle) = SubtitleStyle(font_name='Arial', font_size=18, primary_colour='&H00FFFFFF', secondary_colour='&H000000FF', outline_colour='&H00000000', back_colour='&H00000000', bold=False, italic=False, underline=False, strike_out=False, scale_x=1.0, scale_y=1.0, spacing=0, angle=0, border_style=4, outline=1.0, shadow=0.0, alignment=2, margin_l=10, margin_r=10, margin_v=10)) → str

Add subtitles to the video.

* **Parameters:**
  **style** ([*SubtitleStyle*](#videodb.SubtitleStyle)) – (optional) The style of the subtitles, `SubtitleStyle` object
* **Returns:**
  The stream url of the video with subtitles
* **Return type:**
  str

#### aggregate(index_name: str | None = None, filter: List | Dict | None = None, group_by: str | None = None, metric: str = 'count', limit: int = 100, sort: str | List[Tuple[str, str]] | None = None, index_id: str | None = None) → Dict | List[Dict]

Run a Search V2 aggregate over this video’s indexed records.

Use this for counts, facets, and grouped metrics. `aggregate()` is
V2-only and returns the server aggregate payload directly.

* **Parameters:**
  * **index_name** (*str*) – Optional Search V2 index name.
  * **filter** – Optional Search V2 filter.
  * **group_by** (*str*) – Optional field to group by.
  * **metric** (*str*) – Aggregate metric, default `"count"`.
  * **limit** (*int*) – Maximum number of aggregate rows.
  * **sort** – Optional sort field or `[(field, direction)]` list.
  * **index_id** (*str*) – Optional Search V2 index ID.
* **Returns:**
  Aggregate dict/list; dict responses may include `warnings`.

#### ask(question: str, top_k: int = 15, mode: str = 'default', include_sources: bool = False) → AskResponse

Ask a question over this video’s Search V2 indexes.

`ask()` is Search V2 only; it does not search legacy indexes. If the
server cannot answer from indexed content, warnings are available on
`response.warnings`.

* **Parameters:**
  * **question** (*str*) – Question to answer from the video.
  * **top_k** (*int*) – Maximum number of source shots to retrieve.
  * **mode** (*str*) – Search mode to use.
  * **include_sources** (*bool*) – Include source shots in the response.
* **Returns:**
  `AskResponse` with `answer`, `sources`, and `warnings`.

#### clip(prompt: str, content_type: Literal['spoken', 'visual', 'multimodal'], model_name: Literal['basic', 'pro', 'ultra']) → [SearchResult](#videodb.search.SearchResult)

Generate a clip from the video using a prompt.
:param str prompt: Prompt to generate the clip
:param str content_type: Content type for the clip. Valid options: “spoken”, “visual”, “multimodal”
:param str model_name: Model tier for generation. Valid options: “basic”, “pro”, “ultra”
:return: The search result of the generated clip
:rtype: `SearchResult`

#### delete() → None

Delete the video.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_index(index_id: str) → None

Delete an index.

Removes the index’s retrieval structures. It does not delete the original
video or stored understanding artifacts.

* **Parameters:**
  **index_id** (*str*) – The id of the index to be deleted
* **Raises:**
  * **ValueError** – If `index_id` is not provided
  * [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_scene_collection(collection_id: str) → None

Delete the scene collection.

* **Parameters:**
  **collection_id** (*str*) – The id of the scene collection to be deleted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_scene_index(scene_index_id: str) → None

Delete the scene index.

* **Parameters:**
  **scene_index_id** (*str*) – The id of the scene index to be deleted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### delete_understanding(understanding_id: str) → None

Delete an understanding run.

#### download(name: str | None = None) → dict

Download the video from its stream URL.

* **Parameters:**
  **name** (*str*) – Name for the downloaded file (optional, defaults to video name)
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the download request fails
* **Returns:**
  Download response data
* **Return type:**
  dict

#### extract_scenes(extraction_type: [SceneExtractionType](#videodb.SceneExtractionType) = 'shot', extraction_config: dict = {}, force: bool = False, callback_url: str | None = None) → [SceneCollection](#videodb.scene.SceneCollection) | None

Extract the scenes of the video.

* **Parameters:**
  * **extraction_type** ([*SceneExtractionType*](#videodb.SceneExtractionType)) – (optional) The type of extraction, `SceneExtractionType` object
  * **extraction_config** (*dict*) – 

    (optional) Dictionary of configuration parameters to control how scenes are extracted.
    For time-based extraction (extraction_type=time_based):
    > - ”time” (int, optional): Interval in seconds at which scenes are
    >   segmented. Default is 10 (i.e., every 10 seconds forms a new scene).
    > - ”frame_count” (int, optional): Number of frames to extract per
    >   scene. Default is 1.
    > - ”select_frames” (List[str], optional): Which frames to select from
    >   each segment. Possible values include “first”, “middle”, and “last”.
    >   Default is [“first”].

    For shot-based extraction (extraction_type=shot_based):
    > - ”threshold” (int, optional): Sensitivity for detecting scene changes
    >   (camera shots). The higher the threshold, the fewer scene splits.
    >   Default is 20.
    > - ”frame_count” (int, optional): Number of frames to extract from
    >   each detected shot. Default is 1.
  * **force** (*bool*) – (optional) Force to extract the scenes
  * **callback_url** (*str*) – (optional) URL to receive the callback
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the extraction fails
* **Returns:**
  The scene collection, `SceneCollection` object
* **Return type:**
  [`videodb.scene.SceneCollection`](#videodb.scene.SceneCollection)

#### generate_stream(timeline: List[Tuple[float, float]] | None = None) → str

Generate the stream url of the video.

* **Parameters:**
  **timeline** (*List* *[**Tuple* *[**float* *,* *float* *]* *]*) – (optional) The timeline of the video to be streamed in the format [(start, end)]
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the get_stream fails
* **Returns:**
  The stream url of the video
* **Return type:**
  str

#### generate_thumbnail(time: float | None = None) → str | [Image](#videodb.image.Image)

Generate the thumbnail of the video.

* **Parameters:**
  **time** (*float*) – (optional) The time of the video to generate the thumbnail
* **Returns:**
  `Image` object if time is provided else the thumbnail url
* **Return type:**
  Union[str, [`videodb.image.Image`](#videodb.image.Image)]

#### generate_transcript(force: bool | None = None, language_code: str | None = None) → str

Generate transcript for the video.

* **Parameters:**
  * **force** (*bool*) – Force generate new transcript
  * **language_code** (*str*) – (optional) Language code for transcription.
    Use ISO 639-1 codes (e.g., “en”, “hi”, “fr”) or regional
    variants with underscores (e.g., “en_us”, “en_uk”, “en_au”).
    Defaults to “en_us” if not specified.
* **Returns:**
  Full transcript text as string
* **Return type:**
  str

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True, auto_generate: bool = True) → str

Generate an HTML iframe embed code for the video.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
  * **auto_generate** (*bool*) – If True and player_url is missing, auto-generate it (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### get_index(index_id: str | None = None, name: str | None = None) → Index | None

Get an index manifest by its ID or name.

* **Parameters:**
  * **index_id** (*str*) – (optional) The id of the index
  * **name** (*str*) – (optional) The name of the index
* **Raises:**
  **ValueError** – If neither `index_id` nor `name` is provided
* **Returns:**
  The index, `Index` object
* **Return type:**
  `videodb.index.Index`

#### get_meeting()

Get meeting information associated with the video.

* **Returns:**
  `Meeting` object if meeting is associated, None otherwise
* **Return type:**
  Optional[`videodb.meeting.Meeting`]
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the API request fails

#### get_scene_collection(collection_id: str) → [SceneCollection](#videodb.scene.SceneCollection) | None

Get the scene collection.

* **Parameters:**
  **collection_id** (*str*) – The id of the scene collection
* **Returns:**
  The scene collection
* **Return type:**
  [`videodb.scene.SceneCollection`](#videodb.scene.SceneCollection)

#### get_scene_index(scene_index_id: str) → List | None

Get the scene index.

* **Parameters:**
  **scene_index_id** (*str*) – The id of the scene index
* **Returns:**
  The scene index records
* **Return type:**
  list

#### get_scenes() → list | None

#### Deprecated
Deprecated since version 0.2.0.

Use [`list_scene_index()`](#videodb.video.Video.list_scene_index) and [`get_scene_index()`](#videodb.video.Video.get_scene_index) instead.

Get the scenes of the video.

* **Returns:**
  The scenes of the video
* **Return type:**
  list

#### get_thumbnails() → List[[Image](#videodb.image.Image)]

Get all the thumbnails of the video.

* **Returns:**
  List of `Image` objects
* **Return type:**
  List[[`videodb.image.Image`](#videodb.image.Image)]

#### get_transcript(start: int | None = None, end: int | None = None, segmenter: [Segmenter](#videodb.Segmenter) = 'word', length: int = 1, force: bool | None = None) → List[Dict[str, float | str]]

Get timestamped transcript segments for the video.

* **Parameters:**
  * **start** (*int*) – Start time in seconds (must be >= 0 and <= end)
  * **end** (*int*) – End time in seconds (must be >= 0 and >= start)
  * **segmenter** ([*Segmenter*](#videodb.Segmenter)) – How to split the transcript into segments.
    Must be one of `Segmenter.word` (default, one segment per word),
    `Segmenter.sentence` (one segment per sentence), or
    `Segmenter.time` (fixed-duration segments controlled by *length*)
  * **length** (*int*) – Duration in seconds for each segment when
    *segmenter* is `Segmenter.time` (default 1)
  * **force** (*bool*) – Force re-fetch transcript from the server,
    bypassing the local cache
* **Raises:**
  **ValueError** – If *segmenter* is not a valid value, or if
  *start*/*end* are negative or *start* > *end*
* **Returns:**
  List of dicts with keys: start (float), end (float), text (str)
* **Return type:**
  List[Dict[str, Union[float, str]]]

#### get_transcript_text(start: int | None = None, end: int | None = None) → str

Get plain text transcript for the video.

* **Parameters:**
  * **start** (*int*) – Start time in seconds to get transcript from
  * **end** (*int*) – End time in seconds to get transcript until
  * **force** (*bool*) – Force fetch new transcript
* **Returns:**
  Full transcript text as string
* **Return type:**
  str

#### get_understanding(understanding_id: str) → Understanding

Get an understanding run by id.

* **Parameters:**
  **understanding_id** (*str*) – Understanding run id
* **Returns:**
  `Understanding` object

#### index(source: object | Dict | List, name: str | None = None, use_for: List[str] | None = None, fields: Dict[str, List[str]] | None = None, callback_url: str | None = None) → Index | None

Create a retrieval-ready index from an understanding artifact.

Turns an understanding artifact (or user-provided temporal records) into an
index that declares retrieval capabilities (`use_for`) and field-level
indexing configuration (`fields`).

* **Parameters:**
  * **source** – An `UnderstandingAnalyzer` object (indexed by reference —
    scenes never leave the server), or a dict carrying `scenes` (temporal
    records) or an `understanding_id` reference
  * **name** (*str*) – (optional) User-facing index name. Defaults to the
    artifact/source name on the server.
  * **use_for** (*list*) – (optional) Retrieval capabilities to enable, any of
    `IndexCapability.semantic`,
    `IndexCapability.query`,
    `IndexCapability.aggregate`.
    Defaults to the artifact’s defaults on the server.
  * **fields** (*dict*) – (optional) Field-level indexing configuration mapping
    field groups (`semantic`, `filter`, `aggregate`,
    `sort`) to lists of field names
  * **callback_url** (*str*) – (optional) URL called when indexing completes
* **Raises:**
  * **ValueError** – If `source` is missing or of an unsupported type
  * [**InvalidRequestError**](#videodb.InvalidRequestError) – If the index creation fails
* **Returns:**
  The created index, `Index` object
* **Return type:**
  `videodb.index.Index`

#### index_audio(prompt: str | None = None, model_name: str | None = None, model_config: Dict | None = None, language_code: str | None = None, batch_config: Dict | None = None, name: str | None = None, callback_url: str | None = None) → str | None

Index audio by processing transcript segments through an LLM.

Segments the video transcript, processes each segment with the given
prompt using the specified model, and indexes the results as scene
records for semantic search.

* **Parameters:**
  * **prompt** (*str*) – (optional) Prompt for processing transcript segments
  * **model_name** (*str*) – (optional) LLM tier to use (e.g. “basic”, “pro”, “ultra”)
  * **model_config** (*dict*) – (optional) Model configuration
  * **language_code** (*str*) – (optional) Language code for transcription.
    Use ISO 639-1 codes (e.g., “en”, “hi”, “fr”) or regional
    variants with underscores (e.g., “en_us”, “en_uk”, “en_au”).
    Defaults to “en_us” if not specified.
  * **batch_config** (*dict*) – (optional) Segmentation config with keys:
    - “type”: Segmentation type (“word”, “sentence”, or “time”)
    - “value”: Segment length (words, sentences, or seconds)
    Defaults to {“type”: “word”, “value”: 10}
  * **name** (*str*) – (optional) Name for the scene index
  * **callback_url** (*str*) – (optional) URL to receive the callback
* **Returns:**
  The scene index id
* **Return type:**
  str

#### index_scenes(extraction_type: [SceneExtractionType](#videodb.SceneExtractionType) = 'shot', extraction_config: Dict = {}, prompt: str | None = None, metadata: Dict = {}, model_name: str | None = None, model_config: Dict | None = None, name: str | None = None, scenes: List[[Scene](#videodb.scene.Scene)] | None = None, callback_url: str | None = None, sandbox_id: str | None = None) → str | None

Index the scenes of the video.

* **Parameters:**
  * **extraction_type** ([*SceneExtractionType*](#videodb.SceneExtractionType)) – (optional) The type of extraction, `SceneExtractionType` object
  * **extraction_config** (*dict*) – 

    (optional) Dictionary of configuration parameters to control how scenes are extracted.
    For time-based extraction (extraction_type=time_based):
    > - ”time” (int, optional): Interval in seconds at which scenes are
    >   segmented. Default is 10 (i.e., every 10 seconds forms a new scene).
    > - ”frame_count” (int, optional): Number of frames to extract per
    >   scene. Default is 1.
    > - ”select_frames” (List[str], optional): Which frames to select from
    >   each segment. Possible values include “first”, “middle”, and “last”.
    >   Default is [“first”].

    For shot-based extraction (extraction_type=shot_based):
    > - ”threshold” (int, optional): Sensitivity for detecting scene changes
    >   (camera shots). The higher the threshold, the fewer scene splits.
    >   Default is 20.
    > - ”frame_count” (int, optional): Number of frames to extract from
    >   each detected shot. Default is 1.
  * **prompt** (*str*) – (optional) The prompt for the extraction
  * **model_name** (*str*) – (optional) The model name for the extraction
  * **model_config** (*dict*) – (optional) The model configuration for the extraction
  * **name** (*str*) – (optional) The name of the scene index
  * **scenes** (*list* *[*[*Scene*](#videodb.scene.Scene) *]*) – (optional) The scenes to be indexed, List of `Scene` objects
  * **callback_url** (*str*) – (optional) The callback url
  * **sandbox_id** (*str*) – (optional) ID of the sandbox to route the job to
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the index fails or index already exists
* **Returns:**
  The scene index id
* **Return type:**
  str

#### index_spoken_words(language_code: str | None = None, segmentation_type: SegmentationType | None = 'sentence', force: bool = False, callback_url: str | None = None) → None

Semantic indexing of spoken words in the video.

* **Parameters:**
  * **language_code** (*str*) – (optional) Language code for transcription.
    Use ISO 639-1 codes (e.g., “en”, “hi”, “fr”) or regional
    variants with underscores (e.g., “en_us”, “en_uk”, “en_au”).
    Defaults to “en_us” if not specified.
  * **segmentation_type** (*SegmentationType*) – (optional) Segmentation type used for indexing, `SegmentationType` object
  * **force** (*bool*) – (optional) Force to index the video
  * **callback_url** (*str*) – (optional) URL to receive the callback
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the video is already indexed
* **Returns:**
  None if the indexing is successful
* **Return type:**
  None

#### index_visuals(prompt: str | None = None, batch_config: Dict | None = None, model_name: str | None = None, model_config: Dict | None = None, name: str | None = None, callback_url: str | None = None, sandbox_id: str | None = None) → str | None

Index visuals (scenes) from the video.

* **Parameters:**
  * **prompt** (*str*) – Prompt for scene description
  * **batch_config** (*dict*) – Frame extraction config with keys:
    - “type”: Extraction type (“time” or “shot”). Default is “time”.
    - “value”: Window size in seconds (for time) or threshold (for shot). Default is 10.
    - “frame_count”: Number of frames to extract per window. Default is 1.
    - “select_frames”: Which frames to select (e.g., [“first”, “middle”, “last”]). Default is [“first”].
  * **model_name** (*str*) – Name of the model
  * **model_config** (*dict*) – Configuration for the model
  * **name** (*str*) – Name of the visual index
  * **callback_url** (*str*) – URL to receive the callback (optional)
  * **sandbox_id** (*str*) – ID of the sandbox to route the job to (optional)
* **Returns:**
  The scene index id
* **Return type:**
  str

#### insert_video(video, timestamp: float) → str

Insert a video into another video

* **Parameters:**
  * **video** ([*Video*](#videodb.video.Video)) – The video to be inserted
  * **timestamp** (*float*) – The timestamp where the video should be inserted
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the insert fails
* **Returns:**
  The stream url of the inserted video
* **Return type:**
  str

#### legacy_search(query: str, search_type: str | None = 'semantic', index_type: str | None = 'spoken_word', result_threshold: int | None = None, score_threshold: float | None = None, dynamic_score_percentage: float | None = None, filter: List[Dict[str, Any]] = [], \*\*kwargs) → [SearchResult](#videodb.search.SearchResult)

Search this video using legacy spoken-word or scene indexes.

Use this when you intentionally want older indexes. New applications
should prefer [`search()`](#videodb.video.Video.search), [`semantic_search()`](#videodb.video.Video.semantic_search), [`query()`](#videodb.video.Video.query),
[`aggregate()`](#videodb.video.Video.aggregate), or [`ask()`](#videodb.video.Video.ask) for Search V2 indexes. The `index_id`
keyword is accepted as an alias for `scene_index_id`.

Server-provided migration warnings are available on `result.warnings`.

* **Parameters:**
  * **query** (*str*) – Query to search for.
  * **search_type** ([*SearchType*](#videodb.SearchType)) – Legacy search type.
  * **index_type** ([*IndexType*](#videodb.IndexType)) – Legacy index type.
  * **result_threshold** (*int*) – Number of results to return.
  * **score_threshold** (*float*) – Minimum score threshold.
  * **dynamic_score_percentage** (*float*) – Dynamic score percentage.
  * **filter** (*list*) – Legacy metadata filters.
* **Returns:**
  `SearchResult` with shots and server-provided `warnings`.

#### list_indexes(use_for: str | None = None) → List[Index]

List all the indexes of the video.

* **Parameters:**
  **use_for** (*str*) – (optional) Filter by retrieval capability, any of
  `IndexCapability.semantic`,
  `IndexCapability.query`,
  `IndexCapability.aggregate`
* **Returns:**
  List of `Index` objects
* **Return type:**
  list[`videodb.index.Index`]

#### list_scene_collection()

List all the scene collections.

* **Returns:**
  The scene collections
* **Return type:**
  list

#### list_scene_index() → List

List all the scene indexes.

* **Returns:**
  The scene indexes
* **Return type:**
  list

#### list_understandings() → List[Understanding]

List understanding runs for this video.

#### play() → str

Open the player url in the browser/iframe and return the stream url.

* **Returns:**
  The player url
* **Return type:**
  str

#### query(index_name: str | None = None, filter: List | Dict | None = None, limit: int = 100, return_fields: List | Dict | str | None = None, sort: str | List[Tuple[str, str]] | None = None, index_id: str | None = None) → [SearchResult](#videodb.search.SearchResult)

Run a structured Search V2 query for this video.

`query()` is V2-only and is intended for filtering, sorting, and
retrieving indexed records without natural-language planning.

* **Parameters:**
  * **index_name** (*str*) – Optional Search V2 index name.
  * **filter** – Optional Search V2 filter.
  * **limit** (*int*) – Maximum number of records to return.
  * **return_fields** – Optional fields to include in each result.
  * **sort** – Optional sort field or `[(field, direction)]` list.
  * **index_id** (*str*) – Optional Search V2 index ID.
* **Returns:**
  `SearchResult` with shots and server-provided `warnings`.

#### reframe(start: float | None = None, end: float | None = None, target: str | Dict[str, int] = 'vertical', mode: str = 'smart', callback_url: str | None = None) → [Video](#videodb.video.Video) | None

Reframe video to a new aspect ratio with optional object tracking.

* **Parameters:**
  * **start** (*float*) – Start time in seconds (optional)
  * **end** (*float*) – End time in seconds (optional)
  * **target** (*Union* *[**str* *,* *dict* *]*) – Target format - preset string (e.g., “vertical”, “square”, “landscape”) or {“width”: int, “height”: int}
  * **mode** (*str*) – Reframing mode - “simple” or “smart” (default: “smart”)
  * **callback_url** (*str*) – URL to receive callback when processing completes (optional)
* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the reframe request fails
* **Returns:**
  [`Video`](#videodb.video.Video) object if no callback_url, None otherwise
* **Return type:**
  Optional[[`videodb.video.Video`](#videodb.video.Video)]

#### remove_storage() → None

Remove the video storage.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the storage removal fails
* **Returns:**
  None if the removal is successful
* **Return type:**
  None

#### search(query: str, \*args, config: Dict[str, Any] | None = None, \*\*kwargs) → SearchResponse | [SearchResult](#videodb.search.SearchResult)

Search this video using Search V2 by default.

Pass Search V2 options such as `top_k`, `mode`, `return_fields`,
`include_clip`, `session_id`, or `config` for the new search API.
Calls with legacy options such as `search_type`, `index_type`,
`result_threshold`, `scene_index_id`, `index_id`, `stitch`,
`rerank`, or `rerank_params` are routed to [`legacy_search()`](#videodb.video.Video.legacy_search).
Do not mix Search V2 and legacy options in one call.

Server-provided warnings are exposed on `response.warnings` and are
emitted as Python `UserWarning` messages.

* **Parameters:**
  * **query** (*str*) – Natural-language search query.
  * **config** (*dict*) – Optional Search V2 request configuration.
* **Returns:**
  `SearchResponse` for Search V2, or `SearchResult` for legacy-routed calls.

#### semantic_search(query: str, index_names: List[str] | str | None = None, top_k: int = 10, score_threshold: float | None = None, filter: List | Dict | None = None, return_fields: List | Dict | str | None = None, index_ids: List[str] | str | None = None) → [SearchResult](#videodb.search.SearchResult)

Run direct Search V2 semantic retrieval for this video.

Use `index_names` or `index_ids` to target semantic indexes. Singular
legacy selectors such as `index_name`/`index_id` are not accepted by
this method.

* **Parameters:**
  * **query** (*str*) – Natural-language query.
  * **index_names** – Optional Search V2 semantic index name or names.
  * **top_k** (*int*) – Maximum number of shots to return.
  * **score_threshold** (*float*) – Optional minimum similarity score.
  * **filter** – Optional Search V2 filter.
  * **return_fields** – Optional metadata fields to include.
  * **index_ids** – Optional Search V2 index ID or IDs.
* **Returns:**
  `SearchResult` with shots and server-provided `warnings`.

#### smart_vertical_reframe(start: float | None = None, end: float | None = None, callback_url: str | None = None) → [Video](#videodb.video.Video) | None

Convenience method for object-aware vertical reframing.

Equivalent to calling reframe(target=”vertical”, mode=”smart”).

* **Parameters:**
  * **start** (*float*) – Start time in seconds (optional)
  * **end** (*float*) – End time in seconds (optional)
  * **callback_url** (*str*) – URL to receive callback when processing completes (optional)
* **Returns:**
  [`Video`](#videodb.video.Video) object if no callback_url, None otherwise
* **Return type:**
  Optional[[`videodb.video.Video`](#videodb.video.Video)]

#### translate_transcript(language: str, additional_notes: str = '', callback_url: str | None = None) → List[dict]

Translate transcript of a video to a given language.

* **Parameters:**
  * **language** (*str*) – Language to translate the transcript
  * **additional_notes** (*str*) – Additional notes for the style of language
  * **callback_url** (*str*) – URL to receive the callback (optional)
* **Returns:**
  List of translated transcript
* **Return type:**
  List[dict]

#### understand(analyzers: List[Dict[str, Any]], segmentation: Dict[str, Any] | None = None, sampling: Dict[str, Any] | None = None, transform: Dict[str, Any] | None = None, audio_chunking: Dict[str, Any] | None = None, callback_url: str | None = None, \*\*kwargs) → Understanding

Create an understanding run for this video.

* **Parameters:**
  * **analyzers** (*list*) – Analyzer definitions, such as analyzer type
    `spoken_words`.
  * **segmentation** (*dict*) – Optional run-level segmentation config
  * **sampling** (*dict*) – Optional run-level sampling config
  * **transform** (*dict*) – Optional run-level transform config
  * **audio_chunking** (*dict*) – Optional run-level audio chunking config
  * **callback_url** (*str*) – Optional URL called when the run completes
* **Returns:**
  `Understanding` object

#### update(name: str | None = None) → None

Update the video’s metadata.

* **Parameters:**
  **name** (*str*) – (optional) New name for the video

## Module : videodb.audio (from videodb.audio import class, func)

### *class* videodb.audio.Audio(\_connection, id: str, collection_id: str, \*\*kwargs)

Bases: `object`

Audio class to interact with the Audio

* **Variables:**
  * **id** (*str*) – Unique identifier for the audio
  * **collection_id** (*str*) – ID of the collection this audio belongs to
  * **name** (*str*) – Name of the audio file
  * **length** (*float*) – Duration of the audio in seconds
  * **transcript** (*list*) – Timestamped transcript segments
  * **transcript_text** (*str*) – Full transcript text

#### delete() → None

Delete the audio.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### generate_transcript(force: bool | None = None, language_code: str | None = None, sandbox_id: str | None = None) → dict

Generate transcript for the audio.

* **Parameters:**
  * **force** (*bool*) – Force generate new transcript
  * **language_code** (*str*) – Language code for transcription.
    Use ISO 639-1 codes (e.g., “en”, “hi”, “fr”) or regional
    variants with underscores (e.g., “en_us”, “en_uk”, “en_au”).
    Defaults to “en_us” if not specified.
  * **sandbox_id** (*str*) – Optional sandbox ID to run transcription on a
    Whisper-backed sandbox. When omitted, the default hosted
    transcription path is used.
* **Returns:**
  Success dict if transcript generated or already exists
* **Return type:**
  dict

#### generate_url() → str

Generate the signed url of the audio.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the get_url fails
* **Returns:**
  The signed url of the audio
* **Return type:**
  str

#### get_transcript(start: int | None = None, end: int | None = None, segmenter: [Segmenter](#videodb.Segmenter) = 'word', length: int = 1, force: bool | None = None) → List[Dict[str, float | str]]

Get timestamped transcript segments for the audio.

* **Parameters:**
  * **start** (*int*) – Start time in seconds (must be >= 0 and <= end)
  * **end** (*int*) – End time in seconds (must be >= 0 and >= start)
  * **segmenter** ([*Segmenter*](#videodb.Segmenter)) – How to split the transcript into segments.
    Must be one of `Segmenter.word` (default, one segment per word),
    `Segmenter.sentence` (one segment per sentence), or
    `Segmenter.time` (fixed-duration segments controlled by *length*)
  * **length** (*int*) – Duration in seconds for each segment when
    *segmenter* is `Segmenter.time` (default 1)
  * **force** (*bool*) – Force re-fetch transcript from the server,
    bypassing the local cache
* **Raises:**
  **ValueError** – If *segmenter* is not a valid value, or if
  *start*/*end* are negative or *start* > *end*
* **Returns:**
  List of dicts with keys: start (float), end (float), text (str)
* **Return type:**
  List[Dict[str, Union[float, str]]]

#### get_transcript_text(start: int | None = None, end: int | None = None) → str

Get plain text transcript for the audio.

* **Parameters:**
  * **start** (*int*) – Start time in seconds to get transcript from
  * **end** (*int*) – End time in seconds to get transcript until
  * **force** (*bool*) – Force fetch new transcript
* **Returns:**
  Full transcript text as string
* **Return type:**
  str

## Module : videodb.image (from videodb.image import class, func)

### *class* videodb.image.Frame(\_connection, id: str, video_id: str, scene_id: str, url: str, frame_time: float, description: str)

Bases: [`Image`](#videodb.image.Image)

Frame class to interact with video frames

* **Variables:**
  * **id** (*str*) – Unique identifier for the frame
  * **video_id** (*str*) – ID of the video this frame belongs to
  * **scene_id** (*str*) – ID of the scene this frame belongs to
  * **url** (*str*) – URL of the frame
  * **frame_time** (*float*) – Timestamp of the frame in the video
  * **description** (*str*) – Description of the frame contents

#### describe(prompt: str | None = None, model_name=None, model_config: dict | None = None)

Describe the frame.

* **Parameters:**
  * **prompt** (*str*) – (optional) The prompt to use for the description
  * **model_name** (*str*) – (optional) The model to use for the description
  * **model_config** (*dict*) – (optional) The model configuration for the description
* **Returns:**
  The description of the frame
* **Return type:**
  str

#### to_json()

### *class* videodb.image.Image(\_connection, id: str, collection_id: str, \*\*kwargs)

Bases: `object`

Image class to interact with the Image

* **Variables:**
  * **id** (*str*) – Unique identifier for the image
  * **collection_id** (*str*) – ID of the collection this image belongs to
  * **name** (*str*) – Name of the image file
  * **url** (*str*) – URL of the image

#### delete() → None

Delete the image.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

#### generate_url() → str

Generate the signed url of the image.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the get_url fails
* **Returns:**
  The signed url of the image
* **Return type:**
  str

## Module : videodb.timeline (from videodb.timeline import class, func)

### *class* videodb.timeline.Timeline(connection)

Bases: `object`

#### add_inline(asset: [VideoAsset](#videodb.asset.VideoAsset)) → None

Add a video asset to the timeline

* **Parameters:**
  **asset** ([*VideoAsset*](#videodb.asset.VideoAsset)) – The video asset to add, `VideoAsset` <VideoAsset> object
* **Raises:**
  **ValueError** – If asset is not of type `VideoAsset` <VideoAsset>
* **Returns:**
  None
* **Return type:**
  None

#### add_overlay(start: int, asset: [AudioAsset](#videodb.asset.AudioAsset) | [ImageAsset](#videodb.asset.ImageAsset) | [TextAsset](#videodb.asset.TextAsset)) → None

Add an overlay asset to the timeline

* **Parameters:**
  * **start** (*int*) – The start time of the overlay asset
  * **asset** (*Union* *[*[*AudioAsset*](#videodb.asset.AudioAsset) *,* [*ImageAsset*](#videodb.asset.ImageAsset) *,* [*TextAsset*](#videodb.asset.TextAsset) *]*) – The overlay asset to add, `AudioAsset`, `ImageAsset`, `TextAsset` object
* **Returns:**
  None
* **Return type:**
  None

#### generate_stream() → str

Generate a stream url for the timeline

* **Returns:**
  The stream url
* **Return type:**
  str

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True, auto_generate: bool = True) → str

Generate an HTML iframe embed code for the timeline.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
  * **auto_generate** (*bool*) – If True and player_url is missing, auto-generate it (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### to_json() → dict

## Module : videodb.asset (from videodb.asset import class, func)

### *class* videodb.asset.AudioAsset(asset_id: str, start: float | None = 0, end: float | None = None, disable_other_tracks: bool | None = True, fade_in_duration: int | float | None = 0, fade_out_duration: int | float | None = 0)

Bases: [`MediaAsset`](#videodb.asset.MediaAsset)

#### to_json() → dict

### *class* videodb.asset.ImageAsset(asset_id: str, width: int | str = 100, height: int | str = 100, x: int | str = 80, y: int | str = 20, duration: int | None = None)

Bases: [`MediaAsset`](#videodb.asset.MediaAsset)

#### to_json() → dict

### *class* videodb.asset.MediaAsset(asset_id: str)

Bases: `object`

#### to_json() → dict

### *class* videodb.asset.TextAsset(text: str, duration: int | None = None, style: [TextStyle](#videodb.TextStyle) = TextStyle(fontsize=24, fontcolor='black', fontcolor_expr='', alpha=1.0, font='Sans', box=True, boxcolor='white', boxborderw='10', boxw=0, boxh=0, line_spacing=0, text_align='T', y_align='text', borderw=0, bordercolor='black', expansion='normal', basetime=0, fix_bounds=False, text_shaping=True, shadowcolor='black', shadowx=0, shadowy=0, tabsize=4, x='(main_w-text_w)/2', y='(main_h-text_h)/2'))

Bases: [`MediaAsset`](#videodb.asset.MediaAsset)

#### to_json() → dict

### *class* videodb.asset.VideoAsset(asset_id: str, start: float | None = 0, end: float | None = None)

Bases: [`MediaAsset`](#videodb.asset.MediaAsset)

#### to_json() → dict

### videodb.asset.validate_max_supported(duration: int | float, max_duration: int | float, attribute: str = '') → int | float | None

## Module : videodb.scene (from videodb.scene import class, func)

### *class* videodb.scene.Scene(video_id: str, start: float, end: float, description: str, id: str | None = None, frames: List[[Frame](#videodb.image.Frame)] = [], metadata: dict = {}, connection=None)

Bases: `object`

Scene class to interact with video scenes

* **Variables:**
  * **id** (*str*) – Unique identifier for the scene
  * **video_id** (*str*) – ID of the video this scene belongs to
  * **start** (*float*) – Start time of the scene in seconds
  * **end** (*float*) – End time of the scene in seconds
  * **frames** (*List* *[*[*Frame*](#videodb.image.Frame) *]*) – List of frames in the scene
  * **description** (*str*) – Description of the scene contents

#### describe(prompt: str | None = None, model_name: str | None = None, model_config: Dict | None = None, sandbox_id: str | None = None) → None

Describe the scene.

* **Parameters:**
  * **prompt** (*str*) – (optional) The prompt to use for the description
  * **model_name** (*str*) – (optional) The model to use for the description
  * **model_config** (*dict*) – (optional) The model configuration for the description
  * **sandbox_id** (*str*) – (optional) ID of the sandbox to route the job to
* **Returns:**
  The description of the scene
* **Return type:**
  str

#### to_json()

### *class* videodb.scene.SceneCollection(\_connection, id: str, video_id: str, config: dict, scenes: List[[Scene](#videodb.scene.Scene)])

Bases: `object`

SceneCollection class to interact with collections of scenes

* **Variables:**
  * **id** (*str*) – Unique identifier for the scene collection
  * **video_id** (*str*) – ID of the video these scenes belong to
  * **config** (*dict*) – Configuration settings for the scene collection
  * **scenes** (*List* *[*[*Scene*](#videodb.scene.Scene) *]*) – List of scenes in the collection

#### delete() → None

Delete the scene collection.

* **Raises:**
  [**InvalidRequestError**](#videodb.InvalidRequestError) – If the delete fails
* **Returns:**
  None if the delete is successful
* **Return type:**
  None

## Module : videodb.search (from videodb.search import class, func)

### *class* videodb.search.SearchResult(\_connection, \*\*kwargs)

Bases: `object`

SearchResult class to interact with search results

* **Variables:**
  * **collection_id** (*str*) – ID of the collection this search result belongs to
  * **stream_url** (*str*) – URL to stream the search result
  * **player_url** (*str*) – URL to play the search result in a player
  * **shots** (*list* *[*[*Shot*](#videodb.shot.Shot) *]*) – List of shots in the search result

#### compile() → str

Compile the search result shots into a stream url.

* **Raises:**
  [**SearchError**](#videodb.SearchError) – If no shots are found in the search results
* **Returns:**
  The stream url
* **Return type:**
  str

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True, auto_generate: bool = True) → str

Generate an HTML iframe embed code for the search result.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
  * **auto_generate** (*bool*) – If True and player_url is missing, auto-compile it (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### get_shots() → List[[Shot](#videodb.shot.Shot)]

#### play() → str

Generate a stream url for the shot and open it in the default browser.

* **Returns:**
  The stream url
* **Return type:**
  str

## Module : videodb.shot (from videodb.shot import class, func)

### *class* videodb.shot.Shot(\_connection, video_id: str, video_length: float, video_title: str, start: float, end: float, text: str | None = None, search_score: int | None = None, scene_index_id: str | None = None, scene_index_name: str | None = None, metadata: dict | None = None, stream_url: str | None = None, player_url: str | None = None)

Bases: `object`

Shot class to interact with video shots

* **Variables:**
  * **video_id** (*str*) – Unique identifier for the video
  * **video_length** (*float*) – Duration of the video in seconds
  * **video_title** (*str*) – Title of the video
  * **start** (*float*) – Start time of the shot in seconds
  * **end** (*float*) – End time of the shot in seconds
  * **text** (*str*) – Text content of the shot
  * **search_score** (*int*) – Search relevance score
  * **stream_url** (*str*) – URL to stream the shot
  * **player_url** (*str*) – URL to play the shot in a player
  * **scene_index_id** (*Optional* *[**str* *]*) – ID of the scene index for scene search results
  * **scene_index_name** (*Optional* *[**str* *]*) – Name of the scene index for scene search results
  * **metadata** (*Optional* *[**dict* *]*) – Additional metadata for the shot

#### generate_stream() → str

Generate a stream url for the shot.

* **Returns:**
  The stream url
* **Return type:**
  str

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True, auto_generate: bool = True) → str

Generate an HTML iframe embed code for the shot.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
  * **auto_generate** (*bool*) – If True and player_url is missing, auto-generate it (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### play() → str

Generate a stream url for the shot and open it in the default browser/ notebook.

* **Returns:**
  The stream url
* **Return type:**
  str

## Module : videodb.rtstream (from videodb.rtstream import class, func)

### *class* videodb.rtstream.RTStream(\_connection, id: str, \*\*kwargs)

Bases: `object`

RTStream class to interact with the RTStream

* **Variables:**
  * **id** (*str*) – Unique identifier for the rtstream
  * **name** (*str*) – Name of the rtstream
  * **collection_id** (*str*) – ID of the collection this rtstream belongs to
  * **created_at** (*str*) – Timestamp of the rtstream creation
  * **sample_rate** (*int*) – Sample rate of the rtstream
  * **status** (*str*) – Status of the rtstream
  * **stream_url** (*str*) – Generated playback URL for the rtstream segment
  * **player_url** (*str*) – Player URL for the generated rtstream segment

#### create_alert(event_id: str, callback_url: str, ws_connection_id: str | None = None, segmentation: Dict | None = None, sampling: Dict | None = None, threshold: float = 50, cooldown_seconds: int = 30, profile: str = 'standard') → str

Create a direct alert on the stream.

A direct alert checks one event on the stream’s frames every window. It needs no
understanding and no index. Write the event prompt as a condition that is true or
false, for example “A person is visible in the doorway”. Deduplicate deliveries
on `notification_id`.

* **Parameters:**
  * **event_id** (*str*) – ID of the event, from `Connection.create_event()`
  * **callback_url** (*str*) – HTTPS URL that receives the alert
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time alerts (optional)
  * **segmentation** (*dict*) – Time window, e.g. `{"type": "time", "window": "5s"}`.
    2 to 60 seconds (default: 5 seconds)
  * **sampling** (*dict*) – Frames checked per window, e.g. `{"frame_count": 5}`.
    1 to 5 (default: 5)
  * **threshold** (*float*) – Score from 0 to 100 at or above which the alert fires (default: 50)
  * **cooldown_seconds** (*int*) – Minimum gap between two notifications (default: 30)
  * **profile** (*str*) – Evaluation profile. Only `"standard"` is supported
* **Returns:**
  Alert ID
* **Return type:**
  str

#### disable_alert(alert_id: str) → None

Disable a direct alert on the stream.

* **Parameters:**
  **alert_id** (*str*) – ID of the alert

#### enable_alert(alert_id: str) → None

Enable a direct alert on the stream.

* **Parameters:**
  **alert_id** (*str*) – ID of the alert

#### export(name: str | None = None) → [RTStreamExportResult](#videodb.rtstream.RTStreamExportResult)

Export the latest completed recording as a video or audio asset.

The stream must be stopped before exporting. The call is idempotent:
calling it again returns the same asset without re-ingesting.

* **Parameters:**
  **name** (*str*) – Name for the exported asset (optional, defaults to “{stream_name} - Recording”)
* **Returns:**
  Export result with the asset ID and metadata
* **Return type:**
  [`RTStreamExportResult`](#videodb.rtstream.RTStreamExportResult)

#### generate_stream(start: int, end: int, player_config: Dict[str, str] | None = None) → str

Generate a stream from the rtstream.

* **Parameters:**
  * **start** (*int*) – Start time of the stream in Unix timestamp format
  * **end** (*int*) – End time of the stream in Unix timestamp format
  * **player_config** (*dict*) – Optional player metadata with title,
    description, and slug keys
* **Returns:**
  Stream URL
* **Return type:**
  str

#### get_alert(alert_id: str) → dict

Get one direct alert with its health.

`status` is what was asked for (`enabled` or `disabled`). `runtime_status`
is what is happening (`running`, `pending`, `degraded`,
`waiting_for_stream` or `disabled`). `health` carries `last_evaluated_at`,
`last_error` and `coverage`, and is `None` when it cannot be read.

* **Parameters:**
  **alert_id** (*str*) – ID of the alert
* **Returns:**
  The alert
* **Return type:**
  dict

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True) → str

Generate an HTML iframe embed code for the rtstream.

Note: Unlike other objects, RTStream does not support auto_generate
because generate_stream() requires start and end parameters.
Call generate_stream(start, end) first to populate player_url.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### get_index(index_id: str) → [RTStreamIndex](#videodb.rtstream.RTStreamIndex)

Get an index by id.

* **Parameters:**
  **index_id** (*str*) – ID of the index
* **Returns:**
  [`RTStreamIndex`](#videodb.rtstream.RTStreamIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamIndex`](#videodb.rtstream.RTStreamIndex)

#### get_scene_index(index_id: str) → [RTStreamSceneIndex](#videodb.rtstream.RTStreamSceneIndex)

Get a scene index by its ID.

* **Parameters:**
  **index_id** (*str*) – ID of the scene index
* **Returns:**
  Scene index, [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)

#### get_transcript(page=1, page_size=100, start=None, end=None, since=None, engine=None)

Get transcription data from the rtstream.

* **Parameters:**
  * **page** (*int*) – Page number (default: 1)
  * **page_size** (*int*) – Items per page (default: 100, max: 1000)
  * **start** (*float*) – Start timestamp filter (optional)
  * **end** (*float*) – End timestamp filter (optional)
  * **since** (*float*) – For polling - only get transcriptions after this timestamp (optional)
  * **engine** (*str*) – Transcription engine (default: “AAIS”)
* **Returns:**
  Transcription data with segments and metadata
* **Return type:**
  dict

#### get_understanding(understanding_id: str) → [RTStreamUnderstanding](#videodb.rtstream.RTStreamUnderstanding)

Get an understanding job by id.

* **Parameters:**
  **understanding_id** (*str*) – ID of the understanding job
* **Returns:**
  The understanding job, [`RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding) object
* **Return type:**
  [`videodb.rtstream.RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding)

#### index(source, name=None, use_for=None) → [RTStreamIndex](#videodb.rtstream.RTStreamIndex)

Materialize an understanding output into a searchable index.

* **Parameters:**
  * **source** (*dict*) – understanding output descriptor, e.g.
    `understanding.outputs["scene"]`
  * **name** (*str*) – index name (optional)
  * **use_for** (*list*) – capabilities; defaults to `["semantic"]`
* **Returns:**
  The index, [`RTStreamIndex`](#videodb.rtstream.RTStreamIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamIndex`](#videodb.rtstream.RTStreamIndex)

#### index_audio(prompt: str | None = None, batch_config: dict | None = None, model_name: str | None = None, model_config: dict = {}, name: str | None = None, ws_connection_id: str | None = None, sandbox_id: str | None = None)

Index audio from the rtstream transcript.

* **Parameters:**
  * **prompt** (*str*) – Prompt for summarizing transcript segments
  * **batch_config** (*dict*) – Segmentation config with keys:
    - “type”: Segmentation type (“word”, “sentence”, or “time”)
    - “value”: Segment length (words, sentences, or seconds)
  * **model_name** (*str*) – Name of the model
  * **model_config** (*dict*) – Configuration for the model
  * **name** (*str*) – Name of the audio index
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time updates (optional)
  * **sandbox_id** (*str*) – ID of the sandbox to route self-hosted inference to (optional)
* **Returns:**
  Scene index, [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)

#### index_scenes(extraction_type='time', extraction_config={'frame_count': 5, 'time': 2}, prompt='Describe the scene', model_name=None, model_config={}, name=None, ws_connection_id: str | None = None, sandbox_id: str | None = None)

Index scenes from the rtstream.

* **Parameters:**
  * **extraction_type** (*str*) – Type of extraction
  * **extraction_config** (*dict*) – Configuration for extraction
  * **prompt** (*str*) – Prompt for scene extraction
  * **model_name** (*str*) – Name of the model
  * **model_config** (*dict*) – Configuration for the model
  * **name** (*str*) – Name of the scene index
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time updates (optional)
  * **sandbox_id** (*str*) – ID of the sandbox to route self-hosted inference to (optional)
* **Returns:**
  Scene index, [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)

#### index_spoken_words(prompt: str | None = None, segmenter: str = 'word', length: int = 10, model_name: str | None = None, model_config: dict = {}, name: str | None = None, ws_connection_id: str | None = None, sandbox_id: str | None = None)

Index spoken words from the rtstream transcript.

* **Parameters:**
  * **prompt** (*str*) – Prompt for summarizing transcript segments
  * **segmenter** ([*Segmenter*](#videodb.Segmenter)) – Segmentation type (`Segmenter.word`,
    `Segmenter.sentence`, `Segmenter.time`)
  * **length** (*int*) – Length of segments (words, sentences, or seconds based on segmenter)
  * **model_name** (*str*) – Name of the model
  * **model_config** (*dict*) – Configuration for the model
  * **name** (*str*) – Name of the spoken words index
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time updates (optional)
  * **sandbox_id** (*str*) – ID of the sandbox to route self-hosted inference to (optional)
* **Returns:**
  Scene index, [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)

#### index_visuals(prompt: str | None = None, batch_config: dict | None = None, model_name: str | None = None, model_config: dict = {}, name: str | None = None, ws_connection_id: str | None = None, sandbox_id: str | None = None)

Index visuals (scenes) from the rtstream.

* **Parameters:**
  * **prompt** (*str*) – Prompt for scene description
  * **batch_config** (*dict*) – Frame extraction config with keys:
    - “type”: Only “time” is supported
    - “value”: Window size in seconds
    - “frame_count”: Number of frames to extract per window
  * **model_name** (*str*) – Name of the model
  * **model_config** (*dict*) – Configuration for the model
  * **name** (*str*) – Name of the visual index
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time updates (optional)
  * **sandbox_id** (*str*) – ID of the sandbox to route self-hosted inference to (optional)
* **Returns:**
  Scene index, [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) object
* **Return type:**
  [`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)

#### list_alerts() → List[dict]

List the direct alerts on the stream.

* **Returns:**
  List of alerts
* **Return type:**
  List[dict]

#### list_indexes() → List[[RTStreamIndex](#videodb.rtstream.RTStreamIndex)]

List all indexes on the stream.

* **Returns:**
  List of indexes
* **Return type:**
  List[[`RTStreamIndex`](#videodb.rtstream.RTStreamIndex)]

#### list_scene_indexes()

List all scene indexes for the rtstream.

* **Returns:**
  List of [`RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex) objects
* **Return type:**
  List[[`videodb.rtstream.RTStreamSceneIndex`](#videodb.rtstream.RTStreamSceneIndex)]

#### list_understanding() → List[[RTStreamUnderstanding](#videodb.rtstream.RTStreamUnderstanding)]

List all understanding jobs on the stream.

* **Returns:**
  List of understanding jobs
* **Return type:**
  List[[`RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding)]

#### search(query: str, index_id: str | None = None, result_threshold: int | None = None, score_threshold: float | None = None, dynamic_score_percentage: float | None = None, filter: List[Dict[str, Any]] | None = None) → [RTStreamSearchResult](#videodb.rtstream.RTStreamSearchResult)

Search across scene index records for the rtstream.

* **Parameters:**
  * **query** (*str*) – Query to search for
  * **index_id** (*str*) – Filter by specific scene index (optional)
  * **result_threshold** (*int*) – Number of results to return (optional)
  * **score_threshold** (*float*) – Minimum score threshold (optional)
  * **dynamic_score_percentage** (*float*) – Percentage of dynamic score to consider (optional)
  * **filter** (*list*) – Additional metadata filters (optional)
* **Returns:**
  [`RTStreamSearchResult`](#videodb.rtstream.RTStreamSearchResult) object
* **Return type:**
  [`videodb.rtstream.RTStreamSearchResult`](#videodb.rtstream.RTStreamSearchResult)

#### start()

Connect to the rtstream.

* **Returns:**
  None
* **Return type:**
  None

#### start_transcript(ws_connection_id: str | None = None, engine: str | None = None, language_code: str | None = None, model_name: str | None = None, speaker_labels: bool | None = None, max_speakers: int | None = None, language: str | None = None, keyterms: List[str] | None = None) → dict

Start transcription for the rtstream.

* **Parameters:**
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time transcript updates (optional)
  * **engine** (*str*) – Transcription engine (optional, server defaults to “assemblyai”)
  * **language_code** (*str*) – Spoken language as an ISO 639-1 code, e.g. “es” (optional).
    Without it the language is detected automatically.
  * **model_name** (*str*) – “standard” (default) or “pro”, the more accurate model (optional)
  * **speaker_labels** (*bool*) – Label who speaks on each transcript record and word (optional).
    With “standard”, supported for en, es, fr, de, pt, it or no language.
  * **max_speakers** (*int*) – Upper bound on distinct speakers, 1-10. Requires
    `speaker_labels=True` (optional)
  * **language** (*str*) – Older name for `language_code` (optional)
  * **keyterms** (*list*) – Names, acronyms or terms the transcriber should recognise and
    spell as given: up to 100 strings of at most 50 characters. Requires
    `model_name="pro"` (optional)
* **Raises:**
  **ValueError** – If `language` and `language_code` are both given and differ
* **Returns:**
  Transcription status with start time
* **Return type:**
  dict

#### stop()

Disconnect from the rtstream.

* **Returns:**
  None
* **Return type:**
  None

#### stop_transcript(engine: str | None = None) → dict

Stop transcription for the rtstream.

* **Parameters:**
  **engine** (*str*) – Transcription engine (optional, server defaults to “assemblyai”)
* **Returns:**
  Transcription status with start and end time
* **Return type:**
  dict

#### understand(segmentation: Dict | None = None, analyzers: List[Dict] | None = None, store: bool = True, ws_connection_id: str | None = None) → [RTStreamUnderstanding](#videodb.rtstream.RTStreamUnderstanding)

Start a continuous VLM understanding job on the stream.

Understanding is independent of indexing: it produces VLM output per
stream window and (when `store=True`) persists it so it can be indexed
later. Initial support is one `vlm` analyzer with time segmentation.

* **Parameters:**
  * **segmentation** (*dict*) – Time segmentation, e.g. `{"type": "time", "window": "10s"}`
  * **analyzers** (*list*) – Exactly one VLM analyzer spec, e.g.
    `[{"type": "vlm", "name": "scene", "sampling": {"frame_count": 5}, "config": {"prompt": "...", "model": "basic"}}]`
  * **store** (*bool*) – Persist output for later indexing (default: True)
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time updates (optional)
* **Returns:**
  The understanding job, [`RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding) object
* **Return type:**
  [`videodb.rtstream.RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding)

### *class* videodb.rtstream.RTStreamExportResult(video_id: str, stream_url: str | None = None, player_url: str | None = None, name: str | None = None, duration: float | None = None)

Bases: `object`

Result of exporting an RTStream recording.

* **Variables:**
  * **video_id** (*str*) – ID of the exported video or audio asset
  * **stream_url** (*str*) – URL to stream the exported asset (may be None for audio)
  * **player_url** (*str*) – URL to play the exported asset in a player (may be None for audio)
  * **name** (*str*) – Name of the exported recording
  * **duration** (*float*) – Duration of the exported recording in seconds (may be None on idempotent calls)

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True) → str

Generate an HTML iframe embed code for the exported recording.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

### *class* videodb.rtstream.RTStreamIndex(\_connection, index_id=None, rtstream_id=None, id=None, \*\*kwargs)

Bases: `object`

RTStreamIndex — a continuous index over an understanding output.

Produced by [`RTStream.index()`](#videodb.rtstream.RTStream.index). Materializes an understanding’s stored
output into a searchable index; has its own lifecycle, separate from the
understanding.

* **Variables:**
  * **id** (*str*) – Index id (`idx-...`)
  * **rtstream_id** (*str*) – ID of the parent RTStream
  * **name** (*str*) – Index name
  * **status** (*str*) – `running` | `stopped` | `failed`
  * **use_for** (*list*) – Index capabilities, e.g. `["semantic"]`
  * **source_understanding_id** (*str*) – Understanding this index consumes
  * **output** (*str*) – Analyzer output name being indexed (e.g. `"scene"`)

#### create_alert(event_id, callback_url, ws_connection_id=None) → str

Attach an event alert to this index.

* **Parameters:**
  * **event_id** (*str*) – ID of the event
  * **callback_url** (*str*) – URL to receive the alert callback
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time alerts (optional)
* **Returns:**
  Alert ID
* **Return type:**
  str

#### disable_alert(alert_id)

Disable an alert on this index.

#### enable_alert(alert_id)

Enable an alert on this index.

#### get_records(start=None, end=None, page: int = 1, page_size: int = 100)

Get materialized index records.

* **Parameters:**
  * **start** (*int*) – Start Unix timestamp (optional)
  * **end** (*int*) – End Unix timestamp (optional)
  * **page** (*int*) – Page number
  * **page_size** (*int*) – Records per page
* **Returns:**
  Records payload
* **Return type:**
  dict

#### list_alerts()

List all alerts on this index.

* **Returns:**
  List of alerts
* **Return type:**
  List[dict]

#### refresh() → [RTStreamIndex](#videodb.rtstream.RTStreamIndex)

Reload this index from the server.

#### start()

Resume materializing new understanding output into the index.

#### stop()

Pause materializing. Existing indexed records remain searchable.

### *class* videodb.rtstream.RTStreamSceneIndex(\_connection, rtstream_index_id: str, rtstream_id, \*\*kwargs)

Bases: `object`

RTStreamSceneIndex class to interact with the rtstream scene index

* **Variables:**
  * **rtstream_index_id** (*str*) – Unique identifier for the rtstream scene index
  * **rtstream_id** (*str*) – ID of the rtstream this scene index belongs to
  * **extraction_type** (*str*) – Type of extraction
  * **extraction_config** (*dict*) – Configuration for extraction
  * **prompt** (*str*) – Prompt for scene extraction
  * **name** (*str*) – Name of the scene index
  * **status** (*str*) – Status of the scene index
  * **sandbox_id** (*str*) – Sandbox ID used for self-hosted inference

#### create_alert(event_id, callback_url, ws_connection_id=None) → str

Create an event alert.

* **Parameters:**
  * **event_id** (*str*) – ID of the event
  * **callback_url** (*str*) – URL to receive the alert callback
  * **ws_connection_id** (*str*) – WebSocket connection ID for real-time alerts
* **Returns:**
  Alert ID
* **Return type:**
  str

#### disable_alert(alert_id)

Disable an alert.

* **Parameters:**
  **alert_id** (*str*) – ID of the alert
* **Returns:**
  None
* **Return type:**
  None

#### enable_alert(alert_id)

Enable an alert.

* **Parameters:**
  **alert_id** (*str*) – ID of the alert
* **Returns:**
  None
* **Return type:**
  None

#### get_scenes(start: int | None = None, end: int | None = None, page=1, page_size=100)

Get rtstream scene index scenes.

* **Parameters:**
  * **start** (*int*) – Start time of the scenes
  * **end** (*int*) – End time of the scenes
  * **page** (*int*) – Page number
  * **page_size** (*int*) – Number of scenes per page
* **Returns:**
  List of scenes
* **Return type:**
  List[dict]

#### list_alerts()

List all alerts for the rtstream scene index.

* **Returns:**
  List of alerts
* **Return type:**
  List[dict]

#### start()

Start the scene index.

* **Returns:**
  None
* **Return type:**
  None

#### stop()

Stop the scene index.

* **Returns:**
  None
* **Return type:**
  None

### *class* videodb.rtstream.RTStreamSearchResult(collection_id: str, shots: List[[RTStreamShot](#videodb.rtstream.RTStreamShot)])

Bases: `object`

RTStreamSearchResult class to interact with rtstream search results

* **Variables:**
  * **collection_id** (*str*) – ID of the collection this rtstream belongs to
  * **shots** (*List* *[*[*RTStreamShot*](#videodb.rtstream.RTStreamShot) *]*) – List of shots in the search result

#### get_shots() → List[[RTStreamShot](#videodb.rtstream.RTStreamShot)]

Get the list of shots from the search result.

* **Returns:**
  List of [`RTStreamShot`](#videodb.rtstream.RTStreamShot) objects
* **Return type:**
  List[[`videodb.rtstream.RTStreamShot`](#videodb.rtstream.RTStreamShot)]

### *class* videodb.rtstream.RTStreamShot(\_connection, rtstream_id: str, start: float, end: float, rtstream_name: str | None = None, text: str | None = None, search_score: float | None = None, scene_index_id: str | None = None, scene_index_name: str | None = None, metadata: dict | None = None)

Bases: `object`

RTStreamShot class for rtstream search results

* **Variables:**
  * **rtstream_id** (*str*) – ID of the rtstream
  * **rtstream_name** (*str*) – Name of the rtstream
  * **start** (*float*) – Start time in Unix timestamp
  * **end** (*float*) – End time in Unix timestamp
  * **text** (*str*) – Text content of the shot
  * **search_score** (*float*) – Search relevance score
  * **scene_index_id** (*str*) – ID of the scene index (optional)
  * **scene_index_name** (*str*) – Name of the scene index (optional)
  * **metadata** (*dict*) – Additional metadata (optional)
  * **stream_url** (*str*) – URL to stream the shot
  * **player_url** (*str*) – URL to play the shot in a player

#### generate_stream() → str

Generate a stream url for the shot.

* **Returns:**
  The stream url
* **Return type:**
  str

#### get_embed_code(width: str = '100%', height: int = 405, title: str = 'VideoDB Player', allow_fullscreen: bool = True, auto_generate: bool = True) → str

Generate an HTML iframe embed code for the rtstream shot.

* **Parameters:**
  * **width** (*str*) – Width of the iframe (default: “100%”)
  * **height** (*int*) – Height of the iframe in pixels (default: 405)
  * **title** (*str*) – Title attribute for the iframe (default: “VideoDB Player”)
  * **allow_fullscreen** (*bool*) – Whether to allow fullscreen (default: True)
  * **auto_generate** (*bool*) – If True and player_url is missing, auto-generate it (default: True)
* **Returns:**
  HTML iframe string
* **Return type:**
  str
* **Raises:**
  **ValueError** – If player_url is not available

#### play() → str

Generate a stream url for the shot and open it in the default browser.

* **Returns:**
  The stream url
* **Return type:**
  str

### *class* videodb.rtstream.RTStreamUnderstanding(\_connection, understanding_id: str | None = None, rtstream_id: str | None = None, id: str | None = None, \*\*kwargs)

Bases: `object`

RTStreamUnderstanding class to interact with a continuous understanding job.

Produced by [`RTStream.understand()`](#videodb.rtstream.RTStream.understand). It runs VLM analysis over stream
windows and, when `store=True`, persists the output so it can be indexed
later. Understanding is independent of scene indexing.

* **Variables:**
  * **id** (*str*) – Understanding id (`und-...`)
  * **rtstream_id** (*str*) – ID of the parent RTStream
  * **status** (*str*) – Job status (`running` | `stopped` | `failed`)
  * **store** (*bool*) – Whether output is persisted for later indexing
  * **segmentation** (*dict*) – Time segmentation, e.g. `{"type": "time", "window": "10s"}`
  * **analyzers** (*list*) – Analyzer specs for this understanding
  * **outputs** (*dict*) – Named output source descriptors, e.g. `outputs["scene"]`

#### get_records(start: float, end: float, output: str = 'scene', page: int = 1, page_size: int = 100)

Get understanding output records for a time range.

* **Parameters:**
  * **start** (*float*) – Start Unix timestamp
  * **end** (*float*) – End Unix timestamp
  * **output** (*str*) – Analyzer output name (default: `"scene"`)
  * **page** (*int*) – Page number (default: 1)
  * **page_size** (*int*) – Records per page (default: 100)
* **Returns:**
  Records payload with `records` and `next_page`
* **Return type:**
  dict

#### refresh() → [RTStreamUnderstanding](#videodb.rtstream.RTStreamUnderstanding)

Reload this understanding from the server.

* **Returns:**
  This understanding, updated
* **Return type:**
  [`RTStreamUnderstanding`](#videodb.rtstream.RTStreamUnderstanding)

#### start()

Resume processing new stream windows.

* **Returns:**
  None
* **Return type:**
  None

#### stop()

Pause processing new stream windows. Existing records remain available.

* **Returns:**
  None
* **Return type:**
  None

## Module : videodb.capture_session (from videodb.capture_session import class, func)

### *class* videodb.capture_session.CaptureSession(\_connection, id: str, collection_id: str, \*\*kwargs)

Bases: `object`

CaptureSession class representing a capture session.

* **Variables:**
  * **id** (*str*) – Unique identifier for the session
  * **collection_id** (*str*) – ID of the collection this session belongs to
  * **end_user_id** (*str*) – ID of the end user
  * **client_id** (*str*) – Client-provided session ID
  * **status** (*str*) – Current status of the session
  * **channels** (*list*) – List of channel dicts with id, name, type, is_primary
  * **primary_video_channel_id** (*str*) – Channel ID of the primary video source
  * **export_status** (*str*) – Current export status (exporting, exported, failed)
  * **exported_videos** (*dict*) – Mapping of channel_id to exported video_id

#### *property* displays *: List[[VideoChannel](#videodb.capture.VideoChannel)]*

Video channels in the session.

* **Returns:**
  List of VideoChannel objects
* **Return type:**
  list[[VideoChannel](#videodb.capture.VideoChannel)]

#### export(video_channel_id: str | None = None, ws_connection_id: str | None = None) → dict

Trigger export for this capture session.

Call repeatedly to poll for completion. Returns `export_status`
of `"exporting"` while in progress, `"exported"` with
`video_id`, `stream_url`, and `player_url` when done.

* **Parameters:**
  * **video_channel_id** (*str*) – Optional channel ID of the video to export.
    Defaults to the primary video channel.
  * **ws_connection_id** (*str*) – WebSocket connection ID for push
    notification when export completes (optional).
* **Returns:**
  Export response with session_id, video_channel_id,
  export_status, and video_id/stream_url/player_url when exported.
* **Return type:**
  dict

#### get_rtstream(category: str) → List[[RTStream](#videodb.rtstream.RTStream)]

Get list of RTStreams by category.

* **Parameters:**
  **category** (*str*) – Category to filter by. Use `RTStreamChannelType` constants:
  `RTStreamChannelType.mic`, `RTStreamChannelType.screen`, `RTStreamChannelType.system_audio`.
* **Returns:**
  List of `RTStream` objects
* **Return type:**
  List[[`videodb.rtstream.RTStream`](#videodb.rtstream.RTStream)]

## Module : videodb.capture (from videodb.capture import class, func)

### *class* videodb.capture.AudioChannel(id: str, name: str, client: [CaptureClient](#videodb.capture.CaptureClient) | None = None)

Bases: [`Channel`](#videodb.capture.Channel)

Represents an audio source channel.

### *class* videodb.capture.CaptureClient(client_token: str | None = None, base_url: str | None = None, \*, get_recorder_token=None, max_token_refresh_attempts: int = 3, client_name: str | None = None)

Bases: `object`

Async native capture client. Method arguments use snake_case; native
results and event payloads retain their wire keys (for example recordingId).

#### VALID_PERMISSIONS *= {'accessibility', 'microphone', 'screen-capture', 'screen_capture'}*

#### *async* events()

Yield native event envelopes, including meeting and recording notices.

#### *async* get_audio_activity() → Dict[str, Any]

Read native audio activity without sending init or starting capture.

#### *async* get_capabilities()

#### *async* get_mic_holders() → Dict[str, Any]

Read holders; the first call opts in to native collection and warms up.

#### *async* get_notices()

#### *async* get_permission_status(kind)

Return “granted”, “denied” or “undetermined” without asking the user.

#### *async* get_windows()

#### *property* initialized

#### *property* is_capturing

#### *async* list_channels() → [Channels](#videodb.capture.Channels)

Query the system for available audio and video channels.

* **Returns:**
  Channels object with grouped collections (mics, displays, system_audio).
* **Return type:**
  [Channels](#videodb.capture.Channels)

#### *async* list_local_recordings()

List session jobs for this API environment; does not itself relay them.

The recorder then asks for tokens it needs; each listing starts a fresh
automatic refresh budget.

#### *async* list_recordings(owner)

Adopt owner-scoped retained jobs; a configured provider may resume delivery.

The recorder then asks again for tokens it needs, including after
`recording-token-error`. Each listing starts a fresh automatic refresh budget.

#### *async* pause_tracks(tracks)

#### *async* relay_recording(recording_id, upload_token, \*, owner=None)

Submit fresh authorization; acceptance is not processing completion.

#### *async* request_permission(kind: str) → bool

Request system permissions.

* **Parameters:**
  **kind** (*str*) – One of “microphone”, “screen_capture”
* **Returns:**
  False if denied, else True. True does not prove the user has answered.
  From 0.6.0 it is True only when access is granted.
* **Raises:**
  **ValueError** – If kind is not a valid permission type

#### *async* resume_tracks(tracks)

#### *async* set_window_enabled(enabled, channel_id=None, source_channel_id=None)

#### *async* shutdown(\*, wait_for_processing=None, timeout=900)

Stop capture, wait for delivery, then stop the recorder.

If delivery fails or times out, the default issues a DeprecationWarning and still
stops the recorder. `wait_for_processing=True` raises instead and leaves the
recorder running for recovery, which becomes the default in 0.6.0. `False` does
not wait and suspends retained jobs for recovery.

#### *async* start_recording(\*, owner, collection_id, upload_token, channels, name=None, resolution=None, recording_id=None, live=None)

Authorized deferred capture without live streams; stop queues delivery.

#### *async* start_session(capture_session_id: str, channels: List[[Channel](#videodb.capture.Channel)], primary_video_channel_id: str | None = None, \*, resolution=None)

Start a live session and return the native acknowledgement.

Recorder 0.3.11+ reports who keeps the recording in `delivery`:

- `"recorder"`: the video is delivered after the stop. Capture starts at once, and
  live streams become available on recording-live, not on this response.
- `"server"`: the server keeps the channels with `store=True`.
- `"none"`: nothing is kept.

With the last two this returns once the live streams are ready, which can take minutes.

#### *async* stop_recording(\*, upload_token=None, timeout=None)

Wait for finalization readiness, not ingestion. Timeout is in seconds.

Returns `{"status": "ready", "recordingId", "durationSeconds"}`, or
`{"status": "cancelled"}` when the stop ended capture before any media was
recorded; nothing is then delivered, and `recordingId`/`sessionId` are present
only when the recorder supplied them. During a pending start the timeout counts
from when the start settles.

#### *async* stop_session()

Stop capture; use wait_for_processing for delivery completion.

#### *async* switch_window(channel_id, source_channel_id=None)

#### *async* wait_for_processing(\*, recording_id=None, session_id=None, timeout=900)

Await processing-complete, including cached outcomes. Timeout is seconds.

### *exception* videodb.capture.CaptureCommandError(result)

Bases: `RuntimeError`

Native command rejection with a stable machine-readable code.

`reason` is the plain message. `str(error)` and `args[0]` hold the recorder’s raw
result, as before 0.5.5. From 0.6.0 they hold the plain message too.

### *class* videodb.capture.Channel(id: str, name: str, type: str, client: [CaptureClient](#videodb.capture.CaptureClient) | None = None)

Bases: `object`

Base class for capture channels.

#### *async* pause() → None

Pause recording for this channel.

#### *async* resume() → None

Resume recording for this channel.

#### to_dict() → Dict[str, Any]

Return dictionary representation of the channel.

### *class* videodb.capture.ChannelList(iterable=(), /)

Bases: `list`

List subclass with a default property for channel collections.

#### *property* default *: [Channel](#videodb.capture.Channel) | None*

Get the first (default) channel, or None if empty.

### *class* videodb.capture.Channels(mics: List[[AudioChannel](#videodb.capture.AudioChannel)] | None = None, displays: List[[VideoChannel](#videodb.capture.VideoChannel)] | None = None, system_audio: List[[AudioChannel](#videodb.capture.AudioChannel)] | None = None, cameras: List[[VideoChannel](#videodb.capture.VideoChannel)] | None = None)

Bases: `object`

Container for available channels, grouped by type.

#### all() → List[[Channel](#videodb.capture.Channel)]

Return a flat list of all capturable channels (excludes cameras).

### *class* videodb.capture.VideoChannel(id: str, name: str, client: [CaptureClient](#videodb.capture.CaptureClient) | None = None)

Bases: [`Channel`](#videodb.capture.Channel)

Represents a video source channel.

### videodb.capture.get_capture_binary_path()

Attempts to find the path to the capture binary.
If the optional ‘videodb-capture-bin’ package is not installed,
it raises a RuntimeError with instructions.

## Module : videodb.websocket_client (from videodb.websocket_client import class, func)

### *class* videodb.websocket_client.WebSocketConnection(url: str)

Bases: `object`

Class representing a persistent WebSocket connection for receiving events.

#### *async* close() → None

Close the WebSocket connection.

#### *async* connect() → [WebSocketConnection](#videodb.websocket_client.WebSocketConnection)

Establish the WebSocket connection.

#### *async* receive() → AsyncGenerator[dict, None]

Async generator that yields received messages.

#### *async* send(message: dict) → None

Send a message over the WebSocket.
