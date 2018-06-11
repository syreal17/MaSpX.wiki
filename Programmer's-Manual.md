# Entry Point

The main procedure for MaSpX is "Masp" in the "masp.adb" file.

# Explanations of Files

All files with an "_ns" suffix mean that they do not use SPARK, "not SPARK".

config.ads: Contains constants. Some should definitely be moved to a configuration file eventually, others maybe, maybe not. I'm a little unsure of whether a constant like "WEB_ROOT" can be moved to a file loaded at run-time or if must remain known prior to compilation, because of the SPARK static provers.

error.ads: Contains some string responses for http errors and an enumeration for file io type errors.

fileio_ns.ad*: Implements http GET and HEAD, also contains signatures for some binary files.

http_message.ad*: Implements http data structures and handling methods.

masp.adb: Entry point of MaSpX.

measured_buffer.ad*: http servers deal with many buffers, therefore this data structure is integral to MaSpX. This data structure is what I first SPARK'd and the rest of the SPARK'ing followed from this.

network_ns.ad*: Implements all TCP/IP functions for the server. These library calls are not SPARK'd and thus must be "insulated" from the completely SPARK'd files.

parsing.ad*: Implements parsing and helper functions.

response_strs.ads: This contains many statically defined strings for http messages.

server.ad*: Implements canonicalization, sanitization and fulfillment of requests.

spark-text_io.ad*: A file included from standard SPARK discovery installation that includes SPARK'd text io.

spark.ads: Another standard SPARK discovery installation file.

string_types.ads: Some pre-defined string lengths. Only "RequestURIStringType" and "ParsedRequestURIStringType" is used.

utils.ad*: Just some various helper functions that are SPARK'd.

utils_ns.ad*: Just some various helper functions that are not SPARK'd.

