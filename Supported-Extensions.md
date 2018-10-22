`bindbc-opengl` supports the following OpenGL extensions (this list is a WIP and is incomplete):

## ARB

Support for the following extensions can be enabled all at once via the `GL_ARB` version identifier. Individual extensions can be enabled by using the full extension name (e.g. `GL_ARB_some_extension`) as a version identifier. The file containing the declarations and loader for each extension is linked for reference, but those modules should never be imported directly.

| Extension Name             | Module    | Notes |
|----------------------------|-----------|-------|
| [GL_ARB_base_instance][39] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_bindless_texture][1] | [`arb_01.d`] | Promoted to core in OpenGL version 4.4, but not loaded automatically (the extension declarations have the `ARB` suffix, the core declarations do not). |
| [GL_ARB_blend_func_extended][23] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_cl_event][2] | [`arb_01.d`] | |
| [GL_ARB_compressed_texture_pixel_storage][40] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_compute_variable_group_size][3] | [`arb_01.d`] | |
| [GL_ARB_copy_buffer][12] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_debug_output][4] | [`arb_01.d`] | |
| [GL_ARB_depth_clamp][14] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_depth_buffer_float][5] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_draw_elements_base_vertex][17] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_draw_indirect][28] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_ES2_compatibility][34] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_framebuffer_object][6] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_geometry_shader4][18] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_get_program_binary][35] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_gpu_shader5][27] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_gpu_shader_fp64][29] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_half_float_vertex][7] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_internalformat_query][41] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_map_buffer_range][8] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_occlusion_query2][21] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_provoking_vertex][15] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_sampler_objects][24] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_seamless_cube_map][16] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_separate_shader_objects][36] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_shader_atomic_counters][42] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_shader_image_load_store][43] | [`core_42.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_shader_subroutine][30] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_sync][19] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_tessellation_shader][31] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_texture_compression_rgtc][9] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_multisample][20] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_texture_rg][10] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_storage][44] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_texture_swizzle][22] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_timer_query][25] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_transform_feedback2][32] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_transform_feedback3][33] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_transform_feedback_instanced][45] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_uniform_buffer_object][13] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_vertex_array_object][11] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_vertex_attrib_64bit][37] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_vertex_type_2_10_10_10_rev][26] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_viewport_array][38] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |

[`arb_01.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/arb_01.d
[`core_30.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_30.d
[`core_31.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_31.d
[`core_32.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_32.d
[`core_33.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_33.d
[`core_40.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_40.d
[`core_41.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_41.d
[`core_42.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_42.d

[1]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_bindless_texture.txt
[2]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_cl_event.txt
[3]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_compute_variable_group_size.txt
[4]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_debug_output.txt
[5]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_depth_buffer_float.txt
[6]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_framebuffer_object.txt
[7]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_half_float_vertex.txt
[8]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_map_buffer_range.txt
[9]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_compression_rgtc.txt
[10]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_rg.txt
[11]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_vertex_array_object.txt
[12]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_copy_buffer.txt
[13]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_uniform_buffer_object.txt
[14]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_depth_clamp.txt
[15]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_provoking_vertex.txt
[16]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_seamless_cube_map.txt
[17]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_draw_elements_base_vertex.txt
[18]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_geometry_shader4.txt
[19]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_sync.txt
[20]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_multisample.txt
[21]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_occlusion_query2.txt
[22]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_swizzle.txt
[23]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_blend_func_extended.txt
[24]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_sampler_objects.txt
[25]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_timer_query.txt
[26]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_vertex_type_2_10_10_10_rev.txt
[27]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_gpu_shader5.txt
[28]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_draw_indirect.txt
[29]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_gpu_shader_fp64.txt
[30]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_shader_subroutine.txt
[31]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_tessellation_shader.txt
[32]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_transform_feedback2.txt
[33]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_transform_feedback3.txt
[34]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_ES2_compatibility.txt
[35]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_get_program_binary.txt
[36]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_separate_shader_objects.txt
[37]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_vertex_attrib_64bit.txt
[38]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_viewport_array.txt
[39]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_base_instance.txt
[40]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_compressed_texture_pixel_storage.txt
[41]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_internalformat_query.txt
[42]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_shader_atomic_counters.txt
[43]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_shader_image_load_store.txt
[44]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_storage.txt
[45]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_transform_feedback_instanced.txt