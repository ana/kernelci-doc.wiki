The backend creates a `kernel-ci` dabatase. The schema of the database is listed below, the schema has been created with [https://github.com/pajachiet/pymongo-schema](https://github.com/pajachiet/pymongo-schema) following these steps in the system that's serving the backend:

```
# pip install --upgrade https://github.com/pajachiet/pymongo-schema/archive/master.zip
# python -m pymongo_schema extract --database kernel-ci --format md 
```

## Schema of `kernel-ci`

### Database: kernel-ci
#### Collection: api-token 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |15        |100.0          |oid : 15                               |
|created_on                     |created_on                     |15        |100.0          |date : 15                              |
|email                          |email                          |15        |100.0          |string : 15                            |
|expired                        |expired                        |15        |100.0          |boolean : 15                           |
|expires_on                     |expires_on                     |15        |100.0          |null : 15                              |
|ip_address                     |ip_address                     |15        |100.0          |null : 15                              |
|properties                     |properties                     |15        |100.0          |ARRAY(integer : 240) : 15              |
|token                          |token                          |15        |100.0          |string : 15                            |
|username                       |username                       |15        |100.0          |string : 11, null : 4                  |
|version                        |version                        |15        |100.0          |string : 15                            |

#### Collection: boot 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |6         |100.0          |oid : 6                                |
|arch                           |arch                           |6         |100.0          |string : 6                             |
|board                          |board                          |6         |100.0          |string : 6                             |
|board_instance                 |board_instance                 |6         |100.0          |string : 6                             |
|boot_job_id                    |boot_job_id                    |6         |100.0          |null : 6                               |
|boot_job_path                  |boot_job_path                  |6         |100.0          |null : 6                               |
|boot_job_url                   |boot_job_url                   |6         |100.0          |null : 6                               |
|boot_log                       |boot_log                       |6         |100.0          |string : 6                             |
|boot_log_html                  |boot_log_html                  |6         |100.0          |string : 6                             |
|boot_result_description        |boot_result_description        |6         |100.0          |null : 6                               |
|bootloader                     |bootloader                     |6         |100.0          |null : 6                               |
|bootloader_version             |bootloader_version             |6         |100.0          |null : 6                               |
|build_id                       |build_id                       |6         |100.0          |oid : 4, null : 2                      |
|chainloader                    |chainloader                    |6         |100.0          |null : 6                               |
|compiler                       |compiler                       |6         |100.0          |string : 4, null : 2                   |
|compiler_version               |compiler_version               |6         |100.0          |string : 4, null : 2                   |
|compiler_version_ext           |compiler_version_ext           |6         |100.0          |string : 4, null : 2                   |
|compiler_version_full          |compiler_version_full          |6         |100.0          |string : 4, null : 2                   |
|created_on                     |created_on                     |6         |100.0          |date : 6                               |
|cross_compile                  |cross_compile                  |6         |100.0          |string : 4, null : 2                   |
|defconfig                      |defconfig                      |6         |100.0          |string : 6                             |
|defconfig_full                 |defconfig_full                 |6         |100.0          |string : 6                             |
|device_type                    |device_type                    |6         |100.0          |string : 6                             |
|dtb                            |dtb                            |6         |100.0          |string : 6                             |
|dtb_addr                       |dtb_addr                       |6         |100.0          |null : 6                               |
|dtb_append                     |dtb_append                     |6         |100.0          |null : 6                               |
|endian                         |endian                         |6         |100.0          |string : 6                             |
|fastboot                       |fastboot                       |6         |100.0          |boolean : 6                            |
|fastboot_cmd                   |fastboot_cmd                   |6         |100.0          |null : 6                               |
|file_server_resource           |file_server_resource           |6         |100.0          |null : 6                               |
|file_server_url                |file_server_url                |6         |100.0          |null : 6                               |
|filesystem                     |filesystem                     |6         |100.0          |null : 6                               |
|git_branch                     |git_branch                     |6         |100.0          |string : 6                             |
|git_commit                     |git_commit                     |6         |100.0          |string : 6                             |
|git_describe                   |git_describe                   |6         |100.0          |string : 6                             |
|git_url                        |git_url                        |6         |100.0          |string : 6                             |
|initrd                         |initrd                         |6         |100.0          |null : 6                               |
|initrd_addr                    |initrd_addr                    |6         |100.0          |null : 6                               |
|job                            |job                            |6         |100.0          |string : 6                             |
|job_id                         |job_id                         |6         |100.0          |oid : 4, null : 2                      |
|kernel                         |kernel                         |6         |100.0          |string : 6                             |
|kernel_image                   |kernel_image                   |6         |100.0          |string : 6                             |
|kernel_image_size              |kernel_image_size              |6         |100.0          |integer : 4, null : 2                  |
|lab_name                       |lab_name                       |6         |100.0          |string : 6                             |
|load_addr                      |load_addr                      |6         |100.0          |null : 6                               |
|mach                           |mach                           |6         |100.0          |string : 6                             |
|metadata                       |metadata                       |6         |100.0          |OBJECT : 6                             |
|qemu                           |qemu                           |6         |100.0          |null : 6                               |
|qemu_command                   |qemu_command                   |6         |100.0          |null : 6                               |
|retries                        |retries                        |6         |100.0          |integer : 6                            |
|status                         |status                         |6         |100.0          |string : 6                             |
|time                           |time                           |6         |100.0          |date : 6                               |
|uimage                         |uimage                         |6         |100.0          |null : 6                               |
|uimage_addr                    |uimage_addr                    |6         |100.0          |null : 6                               |
|version                        |version                        |6         |100.0          |string : 6                             |
|warnings                       |warnings                       |6         |100.0          |integer : 6                            |

#### Collection: build 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |4         |100.0          |oid : 4                                |
|arch                           |arch                           |4         |100.0          |string : 4                             |
|build_log                      |build_log                      |4         |100.0          |string : 4                             |
|build_log_size                 |build_log_size                 |4         |100.0          |integer : 4                            |
|build_platform                 |build_platform                 |4         |100.0          |ARRAY(string : 24) : 4                 |
|build_time                     |build_time                     |4         |100.0          |float : 4                              |
|build_type                     |build_type                     |4         |100.0          |string : 4                             |
|compiler                       |compiler                       |4         |100.0          |string : 4                             |
|compiler_version               |compiler_version               |4         |100.0          |string : 4                             |
|compiler_version_ext           |compiler_version_ext           |4         |100.0          |string : 4                             |
|compiler_version_full          |compiler_version_full          |4         |100.0          |string : 4                             |
|created_on                     |created_on                     |4         |100.0          |date : 4                               |
|cross_compile                  |cross_compile                  |4         |100.0          |string : 4                             |
|defconfig                      |defconfig                      |4         |100.0          |string : 4                             |
|defconfig_full                 |defconfig_full                 |4         |100.0          |string : 4                             |
|dirname                        |dirname                        |4         |100.0          |null : 4                               |
|dtb_dir                        |dtb_dir                        |4         |100.0          |string : 4                             |
|dtb_dir_data                   |dtb_dir_data                   |4         |100.0          |ARRAY(string : 703) : 4                |
|errors                         |errors                         |4         |100.0          |integer : 4                            |
|file_server_resource           |file_server_resource           |4         |100.0          |null : 4                               |
|file_server_url                |file_server_url                |4         |100.0          |null : 4                               |
|git_branch                     |git_branch                     |4         |100.0          |string : 4                             |
|git_commit                     |git_commit                     |4         |100.0          |string : 4                             |
|git_describe                   |git_describe                   |4         |100.0          |string : 4                             |
|git_describe_v                 |git_describe_v                 |4         |100.0          |string : 4                             |
|git_url                        |git_url                        |4         |100.0          |string : 4                             |
|job                            |job                            |4         |100.0          |string : 4                             |
|job_id                         |job_id                         |4         |100.0          |oid : 4                                |
|kconfig_fragments              |kconfig_fragments              |4         |100.0          |null : 4                               |
|kernel                         |kernel                         |4         |100.0          |string : 4                             |
|kernel_config                  |kernel_config                  |4         |100.0          |string : 4                             |
|kernel_config_size             |kernel_config_size             |4         |100.0          |integer : 4                            |
|kernel_image                   |kernel_image                   |4         |100.0          |string : 4                             |
|kernel_image_size              |kernel_image_size              |4         |100.0          |integer : 4                            |
|kernel_version                 |kernel_version                 |4         |100.0          |string : 4                             |
|metadata                       |metadata                       |4         |100.0          |OBJECT : 4                             |
|mismatches                     |mismatches                     |4         |100.0          |integer : 4                            |
|modules                        |modules                        |4         |100.0          |null : 4                               |
|modules_dir                    |modules_dir                    |4         |100.0          |null : 4                               |
|modules_size                   |modules_size                   |4         |100.0          |null : 4                               |
|status                         |status                         |4         |100.0          |string : 4                             |
|system_map                     |system_map                     |4         |100.0          |string : 4                             |
|system_map_size                |system_map_size                |4         |100.0          |integer : 4                            |
|text_offset                    |text_offset                    |4         |100.0          |string : 4                             |
|version                        |version                        |4         |100.0          |string : 4                             |
|vmlinux_bss_size               |vmlinux_bss_size               |4         |100.0          |integer : 4                            |
|vmlinux_data_size              |vmlinux_data_size              |4         |100.0          |integer : 4                            |
|vmlinux_file_size              |vmlinux_file_size              |4         |100.0          |integer : 4                            |
|vmlinux_text_size              |vmlinux_text_size              |4         |100.0          |integer : 4                            |
|warnings                       |warnings                       |4         |100.0          |integer : 4                            |

#### Collection: daily_stats 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |9         |100.0          |oid : 9                                |
|biweekly_total_boots           |biweekly_total_boots           |9         |100.0          |integer : 9                            |
|biweekly_total_builds          |biweekly_total_builds          |9         |100.0          |integer : 9                            |
|biweekly_total_jobs            |biweekly_total_jobs            |9         |100.0          |integer : 9                            |
|biweekly_unique_archs          |biweekly_unique_archs          |9         |100.0          |integer : 9                            |
|biweekly_unique_boards         |biweekly_unique_boards         |9         |100.0          |integer : 9                            |
|biweekly_unique_defconfigs     |biweekly_unique_defconfigs     |9         |100.0          |integer : 9                            |
|biweekly_unique_kernels        |biweekly_unique_kernels        |9         |100.0          |integer : 9                            |
|biweekly_unique_machs          |biweekly_unique_machs          |9         |100.0          |integer : 9                            |
|biweekly_unique_trees          |biweekly_unique_trees          |9         |100.0          |integer : 9                            |
|created_on                     |created_on                     |9         |100.0          |date : 9                               |
|daily_total_boots              |daily_total_boots              |9         |100.0          |integer : 9                            |
|daily_total_builds             |daily_total_builds             |9         |100.0          |integer : 9                            |
|daily_total_jobs               |daily_total_jobs               |9         |100.0          |integer : 9                            |
|daily_unique_archs             |daily_unique_archs             |9         |100.0          |integer : 9                            |
|daily_unique_boards            |daily_unique_boards            |9         |100.0          |integer : 9                            |
|daily_unique_defconfigs        |daily_unique_defconfigs        |9         |100.0          |integer : 9                            |
|daily_unique_kernels           |daily_unique_kernels           |9         |100.0          |integer : 9                            |
|daily_unique_machs             |daily_unique_machs             |9         |100.0          |integer : 9                            |
|daily_unique_trees             |daily_unique_trees             |9         |100.0          |integer : 9                            |
|start_date                     |start_date                     |9         |100.0          |date : 9                               |
|total_boots                    |total_boots                    |9         |100.0          |integer : 9                            |
|total_builds                   |total_builds                   |9         |100.0          |integer : 9                            |
|total_jobs                     |total_jobs                     |9         |100.0          |integer : 9                            |
|total_unique_archs             |total_unique_archs             |9         |100.0          |integer : 9                            |
|total_unique_boards            |total_unique_boards            |9         |100.0          |integer : 9                            |
|total_unique_defconfigs        |total_unique_defconfigs        |9         |100.0          |integer : 9                            |
|total_unique_kernels           |total_unique_kernels           |9         |100.0          |integer : 9                            |
|total_unique_machs             |total_unique_machs             |9         |100.0          |integer : 9                            |
|total_unique_trees             |total_unique_trees             |9         |100.0          |integer : 9                            |
|version                        |version                        |9         |100.0          |string : 9                             |
|weekly_total_boots             |weekly_total_boots             |9         |100.0          |integer : 9                            |
|weekly_total_builds            |weekly_total_builds            |9         |100.0          |integer : 9                            |
|weekly_total_jobs              |weekly_total_jobs              |9         |100.0          |integer : 9                            |
|weekly_unique_archs            |weekly_unique_archs            |9         |100.0          |integer : 9                            |
|weekly_unique_boards           |weekly_unique_boards           |9         |100.0          |integer : 9                            |
|weekly_unique_defconfigs       |weekly_unique_defconfigs       |9         |100.0          |integer : 9                            |
|weekly_unique_kernels          |weekly_unique_kernels          |9         |100.0          |integer : 9                            |
|weekly_unique_machs            |weekly_unique_machs            |9         |100.0          |integer : 9                            |
|weekly_unique_trees            |weekly_unique_trees            |9         |100.0          |integer : 9                            |

#### Collection: error_logs 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |4         |100.0          |oid : 4                                |
|arch                           |arch                           |4         |100.0          |string : 4                             |
|build_id                       |build_id                       |4         |100.0          |oid : 4                                |
|compiler                       |compiler                       |4         |100.0          |string : 4                             |
|compiler_version               |compiler_version               |4         |100.0          |string : 4                             |
|compiler_version_ext           |compiler_version_ext           |4         |100.0          |string : 4                             |
|compiler_version_full          |compiler_version_full          |4         |100.0          |string : 4                             |
|created_on                     |created_on                     |4         |100.0          |date : 4                               |
|defconfig                      |defconfig                      |4         |100.0          |string : 4                             |
|defconfig_full                 |defconfig_full                 |4         |100.0          |string : 4                             |
|errors                         |errors                         |4         |100.0          |ARRAY(null : 4) : 4                    |
|errors_count                   |errors_count                   |4         |100.0          |integer : 4                            |
|file_server_resource           |file_server_resource           |4         |100.0          |null : 4                               |
|file_server_url                |file_server_url                |4         |100.0          |null : 4                               |
|git_branch                     |git_branch                     |4         |100.0          |string : 4                             |
|job                            |job                            |4         |100.0          |string : 4                             |
|job_id                         |job_id                         |4         |100.0          |oid : 4                                |
|kernel                         |kernel                         |4         |100.0          |string : 4                             |
|mismatches                     |mismatches                     |4         |100.0          |ARRAY(null : 4) : 4                    |
|mismatches_count               |mismatches_count               |4         |100.0          |integer : 4                            |
|status                         |status                         |4         |100.0          |string : 4                             |
|version                        |version                        |4         |100.0          |string : 4                             |
|warnings                       |warnings                       |4         |100.0          |ARRAY(null : 2, string : 2) : 4        |
|warnings_count                 |warnings_count                 |4         |100.0          |integer : 4                            |

#### Collection: errors_summary 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |3         |100.0          |oid : 3                                |
|created_on                     |created_on                     |3         |100.0          |date : 3                               |
|errors                         |errors                         |3         |100.0          |ARRAY(null : 3) : 3                    |
|git_branch                     |git_branch                     |3         |100.0          |string : 3                             |
|job                            |job                            |3         |100.0          |string : 3                             |
|job_id                         |job_id                         |3         |100.0          |oid : 3                                |
|kernel                         |kernel                         |3         |100.0          |string : 3                             |
|mismatches                     |mismatches                     |3         |100.0          |ARRAY(null : 3) : 3                    |
|version                        |version                        |3         |100.0          |string : 3                             |
|warnings                       |warnings                       |3         |100.0          |ARRAY(ARRAY(None) : 9) : 3             |

#### Collection: job 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |4         |100.0          |oid : 4                                |
|compiler                       |compiler                       |4         |100.0          |string : 4                             |
|compiler_version               |compiler_version               |4         |100.0          |string : 4                             |
|compiler_version_ext           |compiler_version_ext           |4         |100.0          |string : 4                             |
|compiler_version_full          |compiler_version_full          |4         |100.0          |string : 4                             |
|created_on                     |created_on                     |4         |100.0          |date : 4                               |
|cross_compile                  |cross_compile                  |4         |100.0          |string : 4                             |
|git_branch                     |git_branch                     |4         |100.0          |string : 4                             |
|git_commit                     |git_commit                     |4         |100.0          |string : 4                             |
|git_describe                   |git_describe                   |4         |100.0          |string : 4                             |
|git_describe_v                 |git_describe_v                 |4         |100.0          |string : 4                             |
|git_url                        |git_url                        |4         |100.0          |string : 4                             |
|job                            |job                            |4         |100.0          |string : 4                             |
|kernel                         |kernel                         |4         |100.0          |string : 4                             |
|kernel_version                 |kernel_version                 |4         |100.0          |string : 4                             |
|private                        |private                        |4         |100.0          |boolean : 4                            |
|status                         |status                         |4         |100.0          |string : 4                             |
|version                        |version                        |4         |100.0          |string : 4                             |

#### Collection: job_delta 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |1         |100.0          |oid : 1                                |
|compare_to                     |compare_to                     |1         |100.0          |ARRAY(ARRAY(None) : 2) : 1             |
|data                           |data                           |1         |100.0          |ARRAY(OBJECT : 1) : 1                  |
| : baseline                    |baseline                       |1         |100.0          |OBJECT : 1                             |
| :  . build_counts             |build_counts                   |1         |100.0          |ARRAY(integer : 3) : 1                 |
| :  . created_on               |created_on                     |1         |100.0          |date : 1                               |
| :  . git_branch               |git_branch                     |1         |100.0          |string : 1                             |
| :  . git_commit               |git_commit                     |1         |100.0          |string : 1                             |
| :  . git_describe             |git_describe                   |1         |100.0          |string : 1                             |
| :  . git_url                  |git_url                        |1         |100.0          |string : 1                             |
| :  . job                      |job                            |1         |100.0          |string : 1                             |
| :  . job_id                   |job_id                         |1         |100.0          |oid : 1                                |
| :  . kernel                   |kernel                         |1         |100.0          |string : 1                             |
| :  . total_builds             |total_builds                   |1         |100.0          |integer : 1                            |
| : compare_to                  |compare_to                     |1         |100.0          |ARRAY(OBJECT : 1) : 1                  |
| :  : build_counts             |build_counts                   |1         |100.0          |ARRAY(integer : 3) : 1                 |
| :  : created_on               |created_on                     |1         |100.0          |date : 1                               |
| :  : git_branch               |git_branch                     |1         |100.0          |string : 1                             |
| :  : git_commit               |git_commit                     |1         |100.0          |string : 1                             |
| :  : git_describe             |git_describe                   |1         |100.0          |string : 1                             |
| :  : git_url                  |git_url                        |1         |100.0          |string : 1                             |
| :  : job                      |job                            |1         |100.0          |string : 1                             |
| :  : job_id                   |job_id                         |1         |100.0          |oid : 1                                |
| :  : kernel                   |kernel                         |1         |100.0          |string : 1                             |
| :  : total_builds             |total_builds                   |1         |100.0          |integer : 1                            |
| : delta_result                |delta_result                   |1         |100.0          |ARRAY(null : 1) : 1                    |
|job                            |job                            |1         |100.0          |string : 1                             |
|kernel                         |kernel                         |1         |100.0          |string : 1                             |

#### Collection: lab 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |4         |100.0          |oid : 4                                |
|address                        |address                        |4         |100.0          |OBJECT : 4                             |
|contact                        |contact                        |4         |100.0          |OBJECT : 4                             |
| . email                       |email                          |4         |100.0          |string : 4                             |
| . name                        |name                           |4         |100.0          |string : 4                             |
| . surname                     |surname                        |4         |100.0          |string : 4                             |
|created_on                     |created_on                     |4         |100.0          |date : 4                               |
|name                           |name                           |4         |100.0          |string : 4                             |
|private                        |private                        |4         |100.0          |boolean : 4                            |
|token                          |token                          |4         |100.0          |oid : 4                                |
|updated_on                     |updated_on                     |4         |100.0          |null : 4                               |
|version                        |version                        |4         |100.0          |string : 4                             |

#### Collection: report 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |3         |100.0          |oid : 3                                |
|created_on                     |created_on                     |3         |100.0          |date : 3                               |
|errors                         |errors                         |3         |100.0          |ARRAY(null : 3) : 3                    |
|git_branch                     |git_branch                     |3         |100.0          |string : 3                             |
|job                            |job                            |3         |100.0          |string : 3                             |
|kernel                         |kernel                         |3         |100.0          |string : 3                             |
|name                           |name                           |3         |100.0          |string : 3                             |
|status                         |status                         |3         |100.0          |string : 3                             |
|type                           |type                           |3         |100.0          |string : 3                             |
|updated_on                     |updated_on                     |3         |100.0          |date : 3                               |
|version                        |version                        |3         |100.0          |string : 3                             |

#### Collection: test_case 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |42        |100.0          |oid : 42                               |
|attachments                    |attachments                    |42        |100.0          |ARRAY(null : 42) : 42                  |
|created_on                     |created_on                     |42        |100.0          |date : 42                              |
|definition_uri                 |definition_uri                 |42        |100.0          |null : 42                              |
|kvm_guest                      |kvm_guest                      |42        |100.0          |null : 42                              |
|maximum                        |maximum                        |42        |100.0          |null : 42                              |
|measurements                   |measurements                   |42        |100.0          |ARRAY(OBJECT : 28, null : 14) : 42     |
| : unit                        |unit                           |28        |66.67          |string : 28                            |
| : value                       |value                          |28        |66.67          |float : 28                             |
|metadata                       |metadata                       |42        |100.0          |null : 42                              |
|minimum                        |minimum                        |42        |100.0          |null : 42                              |
|name                           |name                           |42        |100.0          |string : 42                            |
|parameters                     |parameters                     |42        |100.0          |OBJECT : 42                            |
|samples                        |samples                        |42        |100.0          |null : 42                              |
|samples_sqr_sum                |samples_sqr_sum                |42        |100.0          |null : 42                              |
|samples_sum                    |samples_sum                    |42        |100.0          |null : 42                              |
|status                         |status                         |42        |100.0          |string : 42                            |
|test_set_id                    |test_set_id                    |42        |100.0          |oid : 42                               |
|test_suite_id                  |test_suite_id                  |42        |100.0          |oid : 42                               |
|test_suite_name                |test_suite_name                |42        |100.0          |null : 42                              |
|time                           |time                           |42        |100.0          |date : 42                              |
|vcs_commit                     |vcs_commit                     |42        |100.0          |null : 42                              |
|version                        |version                        |42        |100.0          |string : 42                            |

#### Collection: test_set 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |8         |100.0          |oid : 8                                |
|created_on                     |created_on                     |8         |100.0          |date : 8                               |
|defects                        |defects                        |8         |100.0          |ARRAY(null : 8) : 8                    |
|definition_uri                 |definition_uri                 |8         |100.0          |null : 8                               |
|metadata                       |metadata                       |8         |100.0          |OBJECT : 8                             |
|name                           |name                           |8         |100.0          |string : 8                             |
|parameters                     |parameters                     |8         |100.0          |OBJECT : 8                             |
|test_case                      |test_case                      |8         |100.0          |ARRAY(oid : 42) : 8                    |
|test_job_id                    |test_job_id                    |8         |100.0          |null : 8                               |
|test_job_path                  |test_job_path                  |8         |100.0          |null : 8                               |
|test_job_url                   |test_job_url                   |8         |100.0          |null : 8                               |
|test_suite_id                  |test_suite_id                  |8         |100.0          |oid : 8                                |
|test_suite_name                |test_suite_name                |8         |100.0          |string : 8                             |
|time                           |time                           |8         |100.0          |integer : 8                            |
|vcs_commit                     |vcs_commit                     |8         |100.0          |null : 8                               |
|version                        |version                        |8         |100.0          |string : 8                             |

#### Collection: test_suite 
|Field_compact_name             |Field_name                     |Count     |Percentage     |Types_count                            |
|-------------------------------|-------------------------------|----------|---------------|---------------------------------------|
|_id                            |_id                            |8         |100.0          |oid : 8                                |
|arch                           |arch                           |8         |100.0          |string : 8                             |
|board                          |board                          |8         |100.0          |string : 8                             |
|board_instance                 |board_instance                 |8         |100.0          |string : 8                             |
|boot_log                       |boot_log                       |8         |100.0          |string : 8                             |
|boot_log_html                  |boot_log_html                  |8         |100.0          |string : 8                             |
|boot_result_description        |boot_result_description        |8         |100.0          |null : 8                               |
|build_id                       |build_id                       |8         |100.0          |oid : 6, null : 2                      |
|compiler                       |compiler                       |8         |100.0          |string : 6, null : 2                   |
|compiler_version               |compiler_version               |8         |100.0          |string : 6, null : 2                   |
|compiler_version_full          |compiler_version_full          |8         |100.0          |string : 6, null : 2                   |
|created_on                     |created_on                     |8         |100.0          |date : 8                               |
|cross_compile                  |cross_compile                  |8         |100.0          |string : 6, null : 2                   |
|defconfig                      |defconfig                      |8         |100.0          |string : 8                             |
|defconfig_full                 |defconfig_full                 |8         |100.0          |string : 8                             |
|definition_uri                 |definition_uri                 |8         |100.0          |null : 8                               |
|device_type                    |device_type                    |8         |100.0          |string : 8                             |
|dtb                            |dtb                            |8         |100.0          |string : 8                             |
|dtb_addr                       |dtb_addr                       |8         |100.0          |null : 8                               |
|endian                         |endian                         |8         |100.0          |string : 8                             |
|file_server_resource           |file_server_resource           |8         |100.0          |null : 8                               |
|file_server_url                |file_server_url                |8         |100.0          |null : 8                               |
|git_branch                     |git_branch                     |8         |100.0          |string : 8                             |
|git_commit                     |git_commit                     |8         |100.0          |string : 8                             |
|git_describe                   |git_describe                   |8         |100.0          |string : 8                             |
|git_url                        |git_url                        |8         |100.0          |string : 8                             |
|initrd_addr                    |initrd_addr                    |8         |100.0          |null : 8                               |
|job                            |job                            |8         |100.0          |string : 8                             |
|job_id                         |job_id                         |8         |100.0          |oid : 6, null : 2                      |
|kernel                         |kernel                         |8         |100.0          |string : 8                             |
|kernel_image                   |kernel_image                   |8         |100.0          |string : 8                             |
|kernel_image_size              |kernel_image_size              |8         |100.0          |null : 8                               |
|lab_name                       |lab_name                       |8         |100.0          |string : 8                             |
|load_addr                      |load_addr                      |8         |100.0          |null : 8                               |
|mach                           |mach                           |8         |100.0          |string : 8                             |
|metadata                       |metadata                       |8         |100.0          |OBJECT : 8                             |
|name                           |name                           |8         |100.0          |string : 8                             |
|qemu                           |qemu                           |8         |100.0          |null : 8                               |
|qemu_command                   |qemu_command                   |8         |100.0          |null : 8                               |
|retries                        |retries                        |8         |100.0          |integer : 8                            |
|test_case                      |test_case                      |8         |100.0          |ARRAY(oid : 42) : 8                    |
|test_set                       |test_set                       |8         |100.0          |ARRAY(oid : 8) : 8                     |
|time                           |time                           |8         |100.0          |date : 8                               |
|vcs_commit                     |vcs_commit                     |8         |100.0          |string : 8                             |
|version                        |version                        |8         |100.0          |string : 8                             |
|warnings                       |warnings                       |8         |100.0          |integer : 8                            |


