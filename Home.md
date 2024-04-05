**Welcome to the DigiKAR AP3 data structure wiki!** 

This wiki explains the data columns used to collect and enrich biographical data from early modern Mainz.
The entries are found in three different types of tables used in AP3:

1) The event-focused factoid lists contain information on who did what, when and where.
2) The separate person names list disambiguates people mentioned in the factoids and assigns an ID to each person.
3) The separate places list specifies historical place names, assigns coordinates, and links them with a Geonames ID.

Not all data columns used in these three types of files were also necessary for data queries and visualisation in the last project phase, which is why the following table outlines which data columns were exported.

The following table describes the harmonized schema for all analytical lenses. It is used to create a database for eventually deriving visualisations.

| New Column Name          | Former Column Name                                      | Data Type | Null | File Origin         |
| ------------------------ | ---------------------------------------------------- | --------- | ---- | ------------------- |
| analytical_lens          | none                                                 | varchar   | yes  | not in original data model |
| event_after_date         | event_after-date                                     | varchar   | yes  | factoid lists       |
| event_before_date        | event_before-date                                    | varchar   | yes  | factoid lists       |
| event_editorial_comment  | editorial_comment                                    | varchar   | yes  | factoid lists       |
| event_end                | event_end                                            | varchar   | yes  | factoid lists       |
| event_historiographical_comment | historiographical_comment                  | varchar   | yes  | factoid lists       |
| event_source             | place_source, source                                | varchar   | yes  | factoid lists       |
| event_source_criticism   | source_criticism                                     | varchar   | yes  | factoid lists       |
| event_source_quotations  | source_quotations                                   | varchar   | yes  | factoid lists       |
| event_start              | event_start                                          | varchar   | yes  | factoid lists       |
| event_type               | event_type                                           | varchar   | no   | factoid lists       |
| event_value              | none                                                 | varchar   | yes  | added from separate dictionary |
| factoid_id               | factoid_id                                           | varchar?  | yes  | factoid lists       |
| institution_name         | inst_name                                            | varchar   | yes  | factoid lists       |
| latitude                 | (geonames/google)_latitude(s)                        | real      | yes  | places list         |
| longitude                | (geonames/google)_longitude(s)                       | real      | yes  | places list         |
| person_alternative_names | alternative_names                                    | varchar   | yes  | factoid lists       |
| person_function          | pers_func                                            | varchar   | yes  | factoid lists       |
| person_id                | pers_id, pers_id_fs, pers_id_mb                     | varchar   | yes  | factoid lists, person names list |
| person_name              | pers_name                                            | varchar   | yes  | factoid lists, person names list |
| person_title             | pers_title                                           | varchar   | yes  | factoid lists       |
| place_geonames_id        | place_geonames_id                                    | varchar   | yes  |  places list       |
| place_geonames_latitude  | place_geonames_latitude                              | varchar   | yes  |  places list       |
| place_geonames_longitude | place_geonames_longitude                             | varchar   | yes  |  places list        |
| place_name               | place_name                                           | varchar   | yes  | factoid lists, places list |
| place_name_old           | place_name_old                                       | varchar   | yes  | places list       |
| place_name_variant_1     | variant_1 (merge all variants into one column)       | varchar   | yes  | places list      |
| place_name_variant_2     | variant_2 (merge all variants into one column)       | varchar   | yes  | places list      |
| place_name_variant_3     | variant_3 (merge all variants into one column)       | varchar   | yes  | places list      |
| place_source             | place_source, source                                | varchar   | yes  | places list       |
| place_type               | Gebiet Territorium                                   | varchar   | yes  | places list      |
| related_persons          | related_persons                                      | varchar? list? | yes  | factoid list         |

Information not included in final data export for visualisation:

| New Column Name          | Former Column Name                                      | Data Type | Null | File Origin         |
| ------------------------ | ---------------------------------------------------- | --------- | ---- | ------------------- |
| person_editorial_comment | editorial_comment                                    | varchar   | yes   | places list        |
| place_geonames_address      | geonames_address                                     | varchar   | yes  | places list         |
| place_community          | community                                            | varchar   | yes   |  places list        |
| place_continent          | continent                                            | varchar   | yes  |  places list       |
| place_editorial_comment  | place_editorial_comment                             | varchar   | yes   |  places list        |
| place_google_address     | place_google_address                                 | varchar   | no   |  places list        |
| place_google_latitude    | place_google_latitude                                | varchar   | no   |  places list       |
| place_google_longitude   | place_google_longitude                               | varchar   | no   |  places list       |
| place_region_1           | region_1                                             | varchar   | yes   | places list      |
| place_region_2           | region_2                                             | varchar   | yes  | places list       |
| place_suffix             | suffix                                               | varchar   | yes  | places list       |


