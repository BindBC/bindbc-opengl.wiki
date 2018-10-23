`bindbc-opengl` currently supports the following OpenGL extensions:

## ARB / KHR

Support for the following extensions can be enabled all at once via the `GL_ARB` version identifier. Individual extensions can be enabled by using the OpenGL name string (e.g. `GL_ARB_some_extension`) as a version identifier. The file containing the declarations and loader for each extension is linked for reference, but those modules should never be imported directly.

| Extension Name String      | Module    | Notes |
|----------------------------|-----------|-------|
| [GL_ARB_base_instance][39] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_bindless_texture][1] | [`arb_01.d`] | Promoted to core in OpenGL version 4.4, but not loaded automatically (the extension declarations have the `ARB` suffix, the core declarations do not). |
| [GL_ARB_blend_func_extended][23] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_buffer_storage][63] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_cl_event][2] | [`arb_01.d`] | |
| [GL_ARB_clear_buffer_object][46] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_clear_texture][64] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_clear_buffer_object][46] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_clip_control][69] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_compressed_texture_pixel_storage][40] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_compute_shader][47] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_compute_variable_group_size][3] | [`arb_01.d`] | |
| [GL_ARB_conditional_render_inverted][70] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_copy_buffer][12] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_copy_image][48] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_cull_distance][71] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_debug_output][4] | [`arb_01.d`] | |
| [GL_ARB_depth_clamp][14] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_depth_buffer_float][5] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_direct_state_access][72] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_draw_elements_base_vertex][17] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_draw_indirect][28] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_enhanced_layouts][65] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_ES2_compatibility][34] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_ES3_compatibility][49] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_ES3_1_compatibility][73] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_explicit_uniform_location][50] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_framebuffer_no_attachments][51] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_framebuffer_object][6] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_geometry_shader4][18] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_get_program_binary][35] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_get_texture_sub_image][74] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_gpu_shader5][27] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_gpu_shader_fp64][29] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_half_float_vertex][7] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_internalformat_query][41] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_internalformat_query2][52] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_invalidate_subdata][53] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_map_buffer_range][8] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_multi_bind][66] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_multi_draw_indirect][54] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_occlusion_query2][21] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_polygon_offset_clamp][78] | [`core_46.d`] | Promoted to core in OpenGL version 4.6 and loaded automatically when `GL_46` is enabled. |
| [GL_ARB_program_interface_query][55] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_provoking_vertex][15] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_query_buffer_object][67] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_sampler_objects][24] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_seamless_cube_map][16] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_separate_shader_objects][36] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_shader_atomic_counters][42] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_shader_image_load_store][43] | [`core_42.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_shader_storage_buffer_object][56] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_shader_subroutine][30] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_stencil_texturing][57] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_sync][19] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_tessellation_shader][31] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_texture_barrier][75] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_ARB_texture_buffer_range][58] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_texture_compression_rgtc][9] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_filter_anisotropic][79] | [`core_46.d`] | Promoted to core in OpenGL version 4.6 and loaded automatically when `GL_46` is enabled. |
| [GL_ARB_texture_mirror_clamp_to_edge][68] | [`core_44.d`] | Promoted to core in OpenGL version 4.4 and loaded automatically when `GL_44` is enabled. |
| [GL_ARB_texture_multisample][20] | [`core_32.d`] | Promoted to core in OpenGL version 3.2 and loaded automatically when `GL_32` is enabled. |
| [GL_ARB_texture_rg][10] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_texture_storage][44] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_texture_storage_multisample][59] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_texture_swizzle][22] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_texture_view][60] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_timer_query][25] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_transform_feedback2][32] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_transform_feedback3][33] | [`core_40.d`] | Promoted to core in OpenGL version 4.0 and loaded automatically when `GL_40` is enabled. |
| [GL_ARB_transform_feedback_instanced][45] | [`core_42.d`] | Promoted to core in OpenGL version 4.2 and loaded automatically when `GL_42` is enabled. |
| [GL_ARB_uniform_buffer_object][13] | [`core_31.d`] | Promoted to core in OpenGL version 3.1 and loaded automatically when `GL_31` is enabled. |
| [GL_ARB_vertex_array_object][11] | [`core_30.d`] | Promoted to core in OpenGL version 3.0 and loaded automatically when `GL_30` is enabled. |
| [GL_ARB_vertex_attrib_64bit][37] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_ARB_vertex_attrib_binding][61] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_ARB_vertex_type_2_10_10_10_rev][26] | [`core_33.d`] | Promoted to core in OpenGL version 3.3 and loaded automatically when `GL_33` is enabled. |
| [GL_ARB_viewport_array][38] | [`core_41.d`] | Promoted to core in OpenGL version 4.1 and loaded automatically when `GL_41` is enabled. |
| [GL_KHR_context_flush_control][76] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |
| [GL_KHR_debug][62] | [`core_43.d`] | Promoted to core in OpenGL version 4.3 and loaded automatically when `GL_43` is enabled. |
| [GL_KHR_robustness][77] | [`core_45.d`] | Promoted to core in OpenGL version 4.5 and loaded automatically when `GL_45` is enabled. |

[`arb_01.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/arb_01.d
[`core_30.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_30.d
[`core_31.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_31.d
[`core_32.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_32.d
[`core_33.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_33.d
[`core_40.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_40.d
[`core_41.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_41.d
[`core_42.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_42.d
[`core_43.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_43.d
[`core_44.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_44.d
[`core_45.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_45.d
[`core_46.d`]: https://github.com/BindBC/bindbc-opengl/blob/master/source/bindbc/opengl/bind/arb/core_46.d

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
[46]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_clear_buffer_object.txt
[47]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_compute_shader.txt
[48]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_copy_image.txt
[49]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_ES3_compatibility.txt
[50]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_explicit_uniform_location.txt
[51]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_framebuffer_no_attachments.txt
[52]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_internalformat_query2.txt
[53]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_invalidate_subdata.txt
[54]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_multi_draw_indirect.txt
[55]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_program_interface_query.txt
[56]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_shader_storage_buffer_object.txt
[57]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_stencil_texturing.txt
[58]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_buffer_range.txt
[59]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_storage_multisample.txt
[60]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_view.txt
[61]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_vertex_attrib_binding.txt
[62]: https://www.khronos.org/registry/OpenGL/extensions/KHR/KHR_debug.txt
[63]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_buffer_storage.txt
[64]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_clear_texture.txt
[65]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_enhanced_layouts.txt
[66]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_multi_bind.txt
[67]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_query_buffer_object.txt
[68]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_mirror_clamp_to_edge.txt
[69]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_clip_control.txt
[70]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_conditional_render_inverted.txt
[71]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_cull_distance.txt
[72]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_direct_state_access.txt
[73]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_ES3_1_compatibility.txt
[74]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_get_texture_sub_image.txt
[75]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_barrier.txt
[76]: https://www.khronos.org/registry/OpenGL/extensions/KHR/KHR_context_flush_control.txt
[77]: https://www.khronos.org/registry/OpenGL/extensions/KHR/KHR_robustness.txt
[78]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_polygon_offset_clamp.txt
[79]: https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_texture_filter_anisotropic.txt