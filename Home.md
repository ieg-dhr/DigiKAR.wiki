**Welcome to the DigiKAR AP3 data structure wiki!** 

This wiki explains the data columns used to collect and enrich biographical data from early modern Mainz.
The entries are found in three different types of tables used in AP3:

1) The event-focused factoid lists contain information on who did what, when and where.
2) The separate person names list disambiguates people mentioned in the factoids and assigns an ID to each person.
3) The separate places list specifies historical place names, assigns coordinates, and links them with a Geonames ID.

Not all data columns used in these three types of files were also necessary for data queries and visualisation in the last project phase, which is why the following table outlines which data columns were exported.

The following table describes the harmonized schema for all analytical lenses. It is used to create a database for eventually deriving visualisations.

| New Column Name         | Current Name/s                            | Data Type | Null | File Origin  |
| ----------------------- | ----------------------------------------- | --------- | ---- | ------------ |
| person_id               | person_id (finales Modell), person_id_fs, person_id_mb | varchar   | yes  | factoid lists |
| person_name             | person_name                               | varchar   | yes  | factoid lists |
| person_function         | person_function                           | varchar   | yes  | factoid lists |
| person_title            | person_title                              | varchar   | yes  | factoid lists |
| factoid_id              | factoid_id                                | varchar?  | yes  | factoid lists |
| event_before_date       | event_before-date                         | varchar   | yes  | factoid lists |
| event_after_date        | event_after-date                          | varchar   | yes  | factoid lists |
| event_start             | event_start                               | varchar   | yes  | factoid lists |
| event_end               | event_end                                 | varchar   | yes  | factoid lists |
| event_type              | event_type                                | varchar   | no   | factoid lists |
| event_value             | -                                         | varchar   | yes  | factoid lists |
| institution_name        | institution_name                          | varchar   | yes  | factoid lists |
| place_name              | place_name                                | varchar   | yes  | factoid lists |
| place_name_geonames     | place_geonames_address                    | varchar   | yes  | factoid lists |
| related_persons         | related_persons                           | varchar? list? | yes  | factoid lists |
| latitude                | (geonames/google)_latitude(s)             | real      | yes  | factoid lists |
| longitude               | (geonames/google)_longitude(s)            | real      | yes  | factoid lists |
| source                  | place_source, source                      | varchar   | yes  | factoid lists |
| source_quotations       | source_quotations                         | varchar   | yes  | factoid lists |
| editorial_comment       | editorial_comment                         | varchar   | yes  | factoid lists |
| source_criticism        | source_criticism                          | varchar   | yes  | factoid lists |
| historiographical_comment | historiographical_comment               | varchar   | yes  | factoid lists |
| analytical_lens         | analytical_lens                           | varchar   | yes? | factoid lists |
| alternative_names       | alternative_names                         | varchar   | yes  | factoid lists |
| event_editorial_comment | event_editorial_comment                   | varchar   | yes  | factoid lists |
| event_historiographical_comment | event_historiographical_comment   | varchar   | yes  | factoid lists |
| place_community         | place_community                           | varchar   | yes  | factoid lists |
| place_continent         | place_continent                           | varchar   | yes  | factoid lists |
| place_editorial_comment| place_editorial_comment                   | varchar   | yes  | factoid lists |
| place_geonames_id      | place_geonames_id                         | varchar   | yes  | factoid lists |
| place_geonames_latitude| place_geonames_latitude                   | varchar   | yes  | factoid lists |
| place_geonames_longitude| place_geonames_longitude                 | varchar   | yes  | factoid lists |
| place_google_address   | place_google_address                      | varchar   | yes  | factoid lists |
| place_google_latitude  | place_google_latitude                     | varchar   | yes  | factoid lists |
| place_google_longitude | place_google_longitude                    | varchar   | yes  | factoid lists |
| place_name_old         | place_name_old                            | varchar   | yes  | factoid lists |
| place_name_variant_1   | place_name_variant_1 (merge all variants into one column) | varchar   | yes  | factoid lists |
| place_name_variant_2   | place_name_variant_2 (merge all variants into one column) | varchar   | yes  | factoid lists |
| place_name_variant_3   | place_name_variant_3 (merge all variants into one column) | varchar   | yes  | factoid lists |
| place_region_1         | place_region_1                            | varchar   | yes  | factoid lists |
| place_region_2         | place_region_2                            | varchar   | yes  | factoid lists |
| place_suffix           | place_suffix                              | varchar   | yes  | factoid lists |
| place_type             | place_type                                | varchar   | yes  | factoid lists |
| person_alternative_names | person_alternative_names               | varchar   | yes  | factoid lists |
| person_editorial_comment | person_editorial_comment               | varchar   | yes  | factoid lists |
| person_frequency
