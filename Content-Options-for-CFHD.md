This is aligned with https://1drv.ms/w/s!AiNJEPgowJnWgbpZesbLvglzCXVlSg?e=YZd9JL, clause 10.2.2

Support for this media profile implies that the device should support playback of content (as defined in clause 10.2.2.5) for all content options enabled by the profile. 
Support for this media profile implies that the device shall support playback of content (as defined in clause 10.2.2.5)  for all parameters suitable for this profile as defined in clause 10.2.1. 
The following content options are highlighted for the purposes of testing the playback requirements and are considered to be the primary options for this version of the specification.  Note that other options supported within the media profile are also valid, but content providers should not expect that they have been tested.
Content options in italics are considered of higher priority for testing and are prioritized as they may for example cause problems during playback.
Source Content Options
•	50Hz video 
•	60Hz video, 60/1.001 Hz 
•	Priority is given to 1920x1080p25 and 1280x720p50
•	16:9 picture aspect ratio square pixel [CMAF], clause 9.2.3 and 9.4.2.2.2. 
•	At least one source sequence with another picture aspect ratio, non-square pixel with conformance cropping following the example in Annex C.8 of [CMAF] specification.
Elementary Stream Encoding Options
•	with and without picture timing SEI message. Details are FFS.
•	with and without VUI timing information. Details are FFS.
CMAF Options
•	Sample entry, see CMAF clause 9.4.1.2. Two options
o	avc1 sample entry type (parameter sets within the CMAF Header) 
o	avc3 sample entry type (in-band parameter sets) without parameter sets within the CMAF header
o	avc3 sample entry type (in-band parameter sets) with parameter sets within the CMAF header
o	See CMAF clause 9.4.1.2 – set the AVC Visual Sample Entry
•	CMAF Fragment durations
o	2 seconds
o	5 seconds
•	Initialization Constraints. Two options
o	Regular Switching Set, do not apply CMAF clause 7.3.4.2 and 9.2.11.4
o	Single initialization constraints, see CMAF clause 7.3.4.2 and 9.2.11.4
•	Fragments containing one or multiple moof/mdat pairs [reference to Media profile spec]
o	Fragment is 1 chunk
o	Fragment contains multiple chunks (p-frame to p-frame with b-frames)
o	Each sample constitutes a chunk (p-frame only)
•	Switching Set encoding following CMAF, Annex C.9 recommendation. At least one of each of the following options 
o	No spatial or temporal subsetting
o	Spatial subsampling of video according to CMAF, Annex C.2 recommendation
o	Spatial and temporal subsampling and scaling of video according to CMAF, Annex C.1 recommendation for each 50 Hz and 60 Hz family
o	CMAF, Annex C.9.3 recommendation for video on demand
o	CMAF, Annex C.9.4 recommendation for low-latency live 
•	Encrypted content. At least one of each of the following options
o	unencrypted
	NOTE:  When creating test content, it should be ensured that test cases covering all the other content options are all available unencrypted (i.e. that we don't have sparse coverage in which some other features are only tested with encrypted content - this would make debugging more challenging).
o	cbcs as defined in Content specification 2019 [X], clause 4.5 for video using cbcs with partial encryption. 
o	Cenc

