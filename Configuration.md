### Configuration

Two example configuration files are given in the [example](example) folder.

- ubodt_config.xml: configuration file for the ubodt_gen program.
- fmm_config.xml: configuration file for the fmm program

#### Configuration of ubodt_gen

- ubodt_config
    + input
        * network
            - file: network file in ESRI shapefile format
            - id: column name storing id
            - source: column name storing source
            - target: column name storing target
    + parameters
        * delta: Upper bound of shortest path distance (**the same spatial unit as the network file**)
    + output
        * file: output file in CSV format or Binary format, detected from the file extension (`csv` or `bin`) automatically.

:warning: **Delta** should be specified in the same spatial unit as the network file. If the reference system is WGS84 (in degree), then 1 degree of latitude or longitude equals to about 111km. It is suggested to try some small values first (e.g., 0.01 degree).

#### Configuration of fmm

- fmm_config
    * input
        - ubodt
            + file: ubodt file path, CSV or Binary format detected from the file extension (`csv` or `bin`) automatically.
            + nhash: hashtable bucket size, recommended to be a prime number
            + multipler: used to get a unique key as `n_o*multiplier+n_d` in hash table, recommended to be the number of nodes in network file
            + delta: optional, the distance used as an estimation if the query is not found in UBODT. (**the same spatial unit as the network file**). It unspecified, the largest distance in UBODT file will be used.
        - network
            + file: network file path, in ESRI shapefile format
            + id: column name storing id
            + source: column name storing source
            + target: column name storing target
        - gps
            + file: GPS trajectory file path, in ESRI shapefile format
            + id: column name storing id
    * parameters
        - k: number of candidates in MM
        - r: search radius r, (**the same spatial unit as the network file**)
        - pf: penalty factor for reversed movement (default:0)
        - gps_error: gps error used in emission probability calculation (**the same spatial unit as the network file**)
    * output
        - fields: fields to be exported (if the `<fields>` is not specified, default fields will be cpath, mgeom)
            + One or more elements in: ogeom, opath, error, offset, spdist, pgeom, cpath, tpath, mgeom. See [fmm_config.xml](https://github.com/cyang-kth/fmm/blob/master/example/fmm_config.xml) for an example
            + all: all the above fields will be exported
        - file: the matched file
