`bindbc-opengl` supports the following OpenGL extensions (this list is a WIP and is incomplete):

## ARB

Support for the following extensions can be enabled all at once via the `GL_ARB` version identifier. Individual extensions can be enabled by using the full extension name (e.g. `GL_ARB_some_extension`) as a version identifier. The file containing the declarations and loader for each extension is linked for reference, but those modules should never be imported directly.

| Extension Name             | Module    | Notes |
|----------------------------|-----------|-------|
| [GL_ARB_bindless_texture][1] | [`arb_01.d`] | Promoted to core in OpenGL version 4.4, but not loaded automatically (the extension declarations have the `ARB` suffix, the core declarations do not). |
| [GL_ARB_blend_func_extended][23] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_cl_event][2] | [`arb_01.d`] | |
| [GL_ARB_compute_variable_group_size][3] | [`arb_01.d`] | |
| [GL_ARB_copy_buffer][12] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_debug_output][4] | [`arb_01.d`] | |
| [GL_ARB_depth_clamp][14] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_depth_buffer_float][5] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_draw_elements_base_vertex][17] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_framebuffer_object][6] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_geometry_shader4][18] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_half_float_vertex][7] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_map_buffer_range][8] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_occlusion_query2][21] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_provoking_vertex][15] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_sampler_objects][24] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_seamless_cube_map][16] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_sync][19] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_texture_compression_rgtc][9] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_multisample][20] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_texture_rg][10] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_swizzle][22] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_timer_query][25] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_uniform_buffer_object][13] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_vertex_array_object][11] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_vertex_type_2_10_10_10_rev][26] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |

[`arb_01.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/arb_01.d
[`core_30.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_30.d
[`core_31.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_31.d
[`core_32.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_32.d
[`core_33.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_33.d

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