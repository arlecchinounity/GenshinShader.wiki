Genshin Impact Shader

// Compiled shader for Windows, Mac, Linux

//////////////////////////////////////////////////////////////////////////
// 
// NOTE: This is *not* a valid shader file, the contents are provided just
// for information and for debugging purposes only.
// 
//////////////////////////////////////////////////////////////////////////
// Skipping shader variants that would not be included into build of current scene.

Shader "SimpleURPToonLitExample(With Outline)" {
Properties {
[Header(High Level Setting)] [ToggleUI]  _IsFace ("Is Face? (please turn on if this is a face material)", Float) = 0.000000
[ToggleUI]  _UseFaceShadowMap ("_UseFaceShadowMap (please turn on this if using dynamic face shadow map)", Float) = 0.000000
[MainTexture] [Header(Base Color)]  _BaseMap ("_BaseMap (Albedo)", 2D) = "white" { }
[HDR] [MainColor]  _BaseColor ("_BaseColor", Color) = (1.000000,1.000000,1.000000,1.000000)
[Header(Alpha)] [Toggle(_UseAlphaClipping)]  _UseAlphaClipping ("_UseAlphaClipping", Float) = 0.000000
 _Cutoff ("_Cutoff (Alpha Cutoff)", Range(0.000000,1.000000)) = 0.500000
[Header(Emission)] [Toggle]  _UseEmission ("_UseEmission (on/off Emission completely)", Float) = 0.000000
[HDR]  _EmissionColor ("_EmissionColor", Color) = (0.000000,0.000000,0.000000,1.000000)
 _EmissionMulByBaseColor ("_EmissionMulByBaseColor", Range(0.000000,1.000000)) = 0.000000
[NoScaleOffset]  _EmissionMap ("_EmissionMap", 2D) = "white" { }
 _EmissionMapChannelMask ("_EmissionMapChannelMask", Vector) = (1.000000,1.000000,1.000000,0.000000)
[Header(Occlusion)] [Toggle]  _UseOcclusion ("_UseOcclusion (on/off Occlusion completely)", Float) = 0.000000
 _OcclusionStrength ("_OcclusionStrength", Range(0.000000,1.000000)) = 1.000000
[NoScaleOffset]  _OcclusionMap ("_OcclusionMap", 2D) = "white" { }
 _OcclusionMapChannelMask ("_OcclusionMapChannelMask", Vector) = (1.000000,0.000000,0.000000,0.000000)
 _OcclusionRemapStart ("_OcclusionRemapStart", Range(0.000000,1.000000)) = 0.000000
 _OcclusionRemapEnd ("_OcclusionRemapEnd", Range(0.000000,1.000000)) = 1.000000
[Header(Lighting)]  _IndirectLightMinColor ("_IndirectLightMinColor", Color) = (0.100000,0.100000,0.100000,1.000000)
 _IndirectLightMultiplier ("_IndirectLightMultiplier", Range(0.000000,1.000000)) = 1.000000
 _DirectLightMultiplier ("_DirectLightMultiplier", Range(0.000000,1.000000)) = 1.000000
 _CelShadeMidPoint ("_CelShadeMidPoint", Range(-1.000000,1.000000)) = -0.500000
 _CelShadeSoftness ("_CelShadeSoftness", Range(0.000000,1.000000)) = 0.050000
 _MainLightIgnoreCelShade ("_MainLightIgnoreCelShade", Range(0.000000,1.000000)) = 0.000000
 _AdditionalLightIgnoreCelShade ("_AdditionalLightIgnoreCelShade", Range(0.000000,1.000000)) = 0.900000
[NoScaleOffset] [Header(Face Lighting)]  _FaceShadowMap ("_FaceShadowMap", 2D) = "white" { }
 _FaceDirectionOffset ("_FaceDirectionOffset", Float) = 0.000000
[ToggleUI]  _FlipFaceDirection ("_FlipFaceDirection", Float) = 0.000000
[Header(Shadow mapping)]  _ReceiveShadowMappingAmount ("_ReceiveShadowMappingAmount", Range(0.000000,1.000000)) = 0.650000
 _ReceiveShadowMappingPosOffset ("_ReceiveShadowMappingPosOffset", Float) = 0.000000
 _ShadowMapColor ("_ShadowMapColor", Color) = (1.000000,0.825000,0.780000,1.000000)
[Header(Outline)]  _OutlineWidth ("_OutlineWidth (World Space)", Range(0.000000,4.000000)) = 1.000000
 _OutlineColor ("_OutlineColor", Color) = (0.500000,0.500000,0.500000,1.000000)
 _OutlineZOffset ("_OutlineZOffset (View Space)", Range(0.000000,1.000000)) = 0.000100
[NoScaleOffset]  _OutlineZOffsetMaskTex ("_OutlineZOffsetMask (black is apply ZOffset)", 2D) = "black" { }
 _OutlineZOffsetMaskRemapStart ("_OutlineZOffsetMaskRemapStart", Range(0.000000,1.000000)) = 0.000000
 _OutlineZOffsetMaskRemapEnd ("_OutlineZOffsetMaskRemapEnd", Range(0.000000,1.000000)) = 1.000000
}
SubShader { 
 Tags { "QUEUE"="Geometry" "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" "UniversalMaterialType"="Lit" }


 // Stats for Vertex shader:
 //        d3d11: 20 avg math (16..25)
 // Stats for Fragment shader:
 //        d3d11: 172 avg math (74..362), 5 texture, 9 avg branch (4..20)
 Pass {
  Name "ForwardLit"
  Tags { "LIGHTMODE"="UniversalForward" "QUEUE"="Geometry" "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" "UniversalMaterialType"="Lit" }
  //////////////////////////////////
  //                              //
  //      Compiled programs       //
  //                              //
  //////////////////////////////////
//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 16 math, 2 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_MatrixVP at 1216
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Vector4 _BaseMap_ST at 16
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[2], immediateIndexed
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 2
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: mov o1.w, l(0)
   2: mul r0.xyz, v0.yyyy, cb1[1].xyzx
   3: mad r0.xyz, cb1[0].xyzx, v0.xxxx, r0.xyzx
   4: mad r0.xyz, cb1[2].xyzx, v0.zzzz, r0.xyzx
   5: add r0.xyz, r0.xyzx, cb1[3].xyzx
   6: mov o1.xyz, r0.xyzx
   7: dp3 r1.x, v1.xyzx, cb1[4].xyzx
   8: dp3 r1.y, v1.xyzx, cb1[5].xyzx
   9: dp3 r1.z, v1.xyzx, cb1[6].xyzx
  10: dp3 r0.w, r1.xyzx, r1.xyzx
  11: max r0.w, r0.w, l(0.000000)
  12: rsq r0.w, r0.w
  13: mul o2.xyz, r0.wwww, r1.xyzx
  14: mul r1.xyzw, r0.yyyy, cb0[77].xyzw
  15: mad r1.xyzw, cb0[76].xyzw, r0.xxxx, r1.xyzw
  16: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r1.xyzw
  17: add o3.xyzw, r0.xyzw, cb0[79].xyzw
  18: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 74 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mov o0.w, r0.w
 104: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 25 math, 2 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Vector4 _BaseMap_ST at 16
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[2], immediateIndexed
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 2
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: mul r0.xyz, v0.yyyy, cb1[1].xyzx
   2: mad r0.xyz, cb1[0].xyzx, v0.xxxx, r0.xyzx
   3: mad r0.xyz, cb1[2].xyzx, v0.zzzz, r0.xyzx
   4: add r0.xyz, r0.xyzx, cb1[3].xyzx
   5: mul r0.w, r0.y, cb0[77].z
   6: mad r0.w, cb0[76].z, r0.x, r0.w
   7: mad r0.w, cb0[78].z, r0.z, r0.w
   8: add r0.w, r0.w, cb0[79].z
   9: div r0.w, r0.w, cb0[21].y
  10: add r0.w, -r0.w, l(1.000000)
  11: mul r0.w, r0.w, cb0[21].z
  12: max r0.w, r0.w, l(0.000000)
  13: mad_sat o1.w, r0.w, cb0[58].z, cb0[58].w
  14: mov o1.xyz, r0.xyzx
  15: dp3 r1.x, v1.xyzx, cb1[4].xyzx
  16: dp3 r1.y, v1.xyzx, cb1[5].xyzx
  17: dp3 r1.z, v1.xyzx, cb1[6].xyzx
  18: dp3 r0.w, r1.xyzx, r1.xyzx
  19: max r0.w, r0.w, l(0.000000)
  20: rsq r0.w, r0.w
  21: mul o2.xyz, r0.wwww, r1.xyzx
  22: mul r1.xyzw, r0.yyyy, cb0[77].xyzw
  23: mad r1.xyzw, cb0[76].xyzw, r0.xxxx, r1.xyzw
  24: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r1.xyzw
  25: add o3.xyzw, r0.xyzw, cb0[79].xyzw
  26: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 76 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 104: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 105: mov o0.w, r0.w
 106: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 16 math, 2 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_MatrixVP at 1216
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Vector4 _BaseMap_ST at 16
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[2], immediateIndexed
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 2
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: mov o1.w, l(0)
   2: mul r0.xyz, v0.yyyy, cb1[1].xyzx
   3: mad r0.xyz, cb1[0].xyzx, v0.xxxx, r0.xyzx
   4: mad r0.xyz, cb1[2].xyzx, v0.zzzz, r0.xyzx
   5: add r0.xyz, r0.xyzx, cb1[3].xyzx
   6: mov o1.xyz, r0.xyzx
   7: dp3 r1.x, v1.xyzx, cb1[4].xyzx
   8: dp3 r1.y, v1.xyzx, cb1[5].xyzx
   9: dp3 r1.z, v1.xyzx, cb1[6].xyzx
  10: dp3 r0.w, r1.xyzx, r1.xyzx
  11: max r0.w, r0.w, l(0.000000)
  12: rsq r0.w, r0.w
  13: mul o2.xyz, r0.wwww, r1.xyzx
  14: mul r1.xyzw, r0.yyyy, cb0[77].xyzw
  15: mad r1.xyzw, cb0[76].xyzw, r0.xxxx, r1.xyzw
  16: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r1.xyzw
  17: add o3.xyzw, r0.xyzw, cb0[79].xyzw
  18: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 124 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], immediateIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb3[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb3[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  48: min r4.w, cb2[11].z, l(4.000000)
  49: add r5.x, cb4[9].w, -cb4[10].x
  50: add r5.y, cb4[9].w, cb4[10].x
  51: add r5.y, -r5.x, r5.y
  52: add r4.z, r4.z, -r5.x
  53: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  54: mul_sat r4.z, r4.z, r5.y
  55: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  56: mul r4.z, r4.z, r4.z
  57: mul r4.z, r4.z, r5.z
  58: mul r4.z, r1.w, r4.z
  59: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  60: mad r6.x, r4.z, l(0.500000), l(0.500000)
  61: movc r4.z, r5.z, r6.x, r4.z
  62: ne r6.x, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  70: add r6.w, -cb0[6].y, cb2[1].y
  71: lt r6.w, r6.w, l(0.000000)
  72: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  73: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  74: mul r7.x, r6.w, r7.x
  75: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  76: mul r6.y, r6.w, r6.y
  77: lt r6.y, l(0.000000), r6.y
  78: movc r6.y, r6.y, r3.x, r2.x
  79: ge r6.z, cb4[10].z, l(1.000000)
  80: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  81: mad r6.w, r6.z, r7.x, l(0.500000)
  82: ge r7.x, r6.w, -r6.w
  83: movc r7.x, r7.x, l(1.000000), l(-1.000000)
  84: mul r6.w, r6.w, r7.x
  85: frc r6.w, r6.w
  86: mul r6.w, r6.w, r7.x
  87: ge r6.y, r6.y, r6.w
  88: and r6.y, r6.y, l(0x3f800000)
  89: movc r4.z, r5.w, r6.y, r4.z
  90: add r4.x, r4.x, l(-1.000000)
  91: mad r4.x, cb4[10].w, r4.x, l(1.000000)
  92: movc r4.x, r4.y, l(1.000000), r4.x
  93: mul r4.x, r4.x, r4.z
  94: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
  95: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
  96: mul r4.xyz, r4.wwww, r4.xyzx
  97: mov_sat r8.xyz, cb0[7].xyzx
  98: min r4.w, cb0[11].x, cb2[11].y
  99: ftoi r4.w, r4.w
 100: mov r10.xyz, l(0,0,0,0)
 101: mov r6.y, l(0)
 102: loop 
 103:   ige r6.w, r6.y, r4.w
 104:   breakc_nz r6.w
 105:   ushr r6.w, r6.y, l(2)
 106:   and r7.w, r6.y, l(3)
 107:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 108:   ftoi r6.w, r6.w
 109:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 110:   dp3 r7.w, r11.xyzx, r11.xyzx
 111:   max r7.w, r7.w, l(0.000061)
 112:   rsq r8.w, r7.w
 113:   mul r11.xzw, r8.wwww, r11.xxyz
 114:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 115:   mul r7.w, r7.w, cb1[r6.w + 512].x
 116:   mad r7.w, -r7.w, r7.w, l(1.000000)
 117:   max r7.w, r7.w, l(0.000000)
 118:   mul r7.w, r7.w, r7.w
 119:   mul r7.w, r7.w, r9.w
 120:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 121:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 122:   mul r9.w, r9.w, r9.w
 123:   mul r7.w, r7.w, r9.w
 124:   dp3 r9.w, r2.yzwy, r11.xzwx
 125:   min r7.w, r7.w, l(4.000000)
 126:   add r9.w, -r5.x, r9.w
 127:   mul_sat r9.w, r5.y, r9.w
 128:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 129:   mul r9.w, r9.w, r9.w
 130:   mul r9.w, r9.w, r10.w
 131:   mul r9.w, r1.w, r9.w
 132:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 133:   movc r9.w, r5.z, r10.w, r9.w
 134:   dp2 r12.x, r11.wxww, r9.xyxx
 135:   dp2 r12.y, r11.wxww, r9.yzyy
 136:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 137:   mad r8.w, -r11.y, r8.w, cb2[1].y
 138:   lt r8.w, r8.w, l(0.000000)
 139:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 140:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 141:   mul r10.w, r8.w, r10.w
 142:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 143:   mul r8.w, r8.w, r11.x
 144:   lt r8.w, l(0.000000), r8.w
 145:   movc r8.w, r8.w, r3.x, r2.x
 146:   mad r10.w, r6.z, r10.w, l(0.500000)
 147:   ge r11.x, r10.w, -r10.w
 148:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 149:   mul r10.w, r10.w, r11.x
 150:   frc r10.w, r10.w
 151:   mul r10.w, r10.w, r11.x
 152:   ge r8.w, r8.w, r10.w
 153:   and r8.w, r8.w, l(0x3f800000)
 154:   movc r8.w, r5.w, r8.w, r9.w
 155:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 156:   mul r11.xyz, r7.wwww, r11.xyzx
 157:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 158:   mul r11.xyz, r11.xyzx, r12.xyzx
 159:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 160:   iadd r6.y, r6.y, l(1)
 161: endloop 
 162: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 163: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 164: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 165: max r2.xyz, r2.xyzx, r3.yzwy
 166: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 167: mov o0.w, r0.w
 168: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 25 math, 2 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Vector4 _BaseMap_ST at 16
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[2], immediateIndexed
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 2
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: mul r0.xyz, v0.yyyy, cb1[1].xyzx
   2: mad r0.xyz, cb1[0].xyzx, v0.xxxx, r0.xyzx
   3: mad r0.xyz, cb1[2].xyzx, v0.zzzz, r0.xyzx
   4: add r0.xyz, r0.xyzx, cb1[3].xyzx
   5: mul r0.w, r0.y, cb0[77].z
   6: mad r0.w, cb0[76].z, r0.x, r0.w
   7: mad r0.w, cb0[78].z, r0.z, r0.w
   8: add r0.w, r0.w, cb0[79].z
   9: div r0.w, r0.w, cb0[21].y
  10: add r0.w, -r0.w, l(1.000000)
  11: mul r0.w, r0.w, cb0[21].z
  12: max r0.w, r0.w, l(0.000000)
  13: mad_sat o1.w, r0.w, cb0[58].z, cb0[58].w
  14: mov o1.xyz, r0.xyzx
  15: dp3 r1.x, v1.xyzx, cb1[4].xyzx
  16: dp3 r1.y, v1.xyzx, cb1[5].xyzx
  17: dp3 r1.z, v1.xyzx, cb1[6].xyzx
  18: dp3 r0.w, r1.xyzx, r1.xyzx
  19: max r0.w, r0.w, l(0.000000)
  20: rsq r0.w, r0.w
  21: mul o2.xyz, r0.wwww, r1.xyzx
  22: mul r1.xyzw, r0.yyyy, cb0[77].xyzw
  23: mad r1.xyzw, cb0[76].xyzw, r0.xxxx, r1.xyzw
  24: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r1.xyzw
  25: add o3.xyzw, r0.xyzw, cb0[79].xyzw
  26: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 126 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], immediateIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb3[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb3[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  48: min r4.w, cb2[11].z, l(4.000000)
  49: add r5.x, cb4[9].w, -cb4[10].x
  50: add r5.y, cb4[9].w, cb4[10].x
  51: add r5.y, -r5.x, r5.y
  52: add r4.z, r4.z, -r5.x
  53: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  54: mul_sat r4.z, r4.z, r5.y
  55: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  56: mul r4.z, r4.z, r4.z
  57: mul r4.z, r4.z, r5.z
  58: mul r4.z, r1.w, r4.z
  59: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  60: mad r6.x, r4.z, l(0.500000), l(0.500000)
  61: movc r4.z, r5.z, r6.x, r4.z
  62: ne r6.x, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  70: add r6.w, -cb0[6].y, cb2[1].y
  71: lt r6.w, r6.w, l(0.000000)
  72: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  73: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  74: mul r7.x, r6.w, r7.x
  75: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  76: mul r6.y, r6.w, r6.y
  77: lt r6.y, l(0.000000), r6.y
  78: movc r6.y, r6.y, r3.x, r2.x
  79: ge r6.z, cb4[10].z, l(1.000000)
  80: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  81: mad r6.w, r6.z, r7.x, l(0.500000)
  82: ge r7.x, r6.w, -r6.w
  83: movc r7.x, r7.x, l(1.000000), l(-1.000000)
  84: mul r6.w, r6.w, r7.x
  85: frc r6.w, r6.w
  86: mul r6.w, r6.w, r7.x
  87: ge r6.y, r6.y, r6.w
  88: and r6.y, r6.y, l(0x3f800000)
  89: movc r4.z, r5.w, r6.y, r4.z
  90: add r4.x, r4.x, l(-1.000000)
  91: mad r4.x, cb4[10].w, r4.x, l(1.000000)
  92: movc r4.x, r4.y, l(1.000000), r4.x
  93: mul r4.x, r4.x, r4.z
  94: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
  95: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
  96: mul r4.xyz, r4.wwww, r4.xyzx
  97: mov_sat r8.xyz, cb0[7].xyzx
  98: min r4.w, cb0[11].x, cb2[11].y
  99: ftoi r4.w, r4.w
 100: mov r10.xyz, l(0,0,0,0)
 101: mov r6.y, l(0)
 102: loop 
 103:   ige r6.w, r6.y, r4.w
 104:   breakc_nz r6.w
 105:   ushr r6.w, r6.y, l(2)
 106:   and r7.w, r6.y, l(3)
 107:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 108:   ftoi r6.w, r6.w
 109:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 110:   dp3 r7.w, r11.xyzx, r11.xyzx
 111:   max r7.w, r7.w, l(0.000061)
 112:   rsq r8.w, r7.w
 113:   mul r11.xzw, r8.wwww, r11.xxyz
 114:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 115:   mul r7.w, r7.w, cb1[r6.w + 512].x
 116:   mad r7.w, -r7.w, r7.w, l(1.000000)
 117:   max r7.w, r7.w, l(0.000000)
 118:   mul r7.w, r7.w, r7.w
 119:   mul r7.w, r7.w, r9.w
 120:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 121:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 122:   mul r9.w, r9.w, r9.w
 123:   mul r7.w, r7.w, r9.w
 124:   dp3 r9.w, r2.yzwy, r11.xzwx
 125:   min r7.w, r7.w, l(4.000000)
 126:   add r9.w, -r5.x, r9.w
 127:   mul_sat r9.w, r5.y, r9.w
 128:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 129:   mul r9.w, r9.w, r9.w
 130:   mul r9.w, r9.w, r10.w
 131:   mul r9.w, r1.w, r9.w
 132:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 133:   movc r9.w, r5.z, r10.w, r9.w
 134:   dp2 r12.x, r11.wxww, r9.xyxx
 135:   dp2 r12.y, r11.wxww, r9.yzyy
 136:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 137:   mad r8.w, -r11.y, r8.w, cb2[1].y
 138:   lt r8.w, r8.w, l(0.000000)
 139:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 140:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 141:   mul r10.w, r8.w, r10.w
 142:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 143:   mul r8.w, r8.w, r11.x
 144:   lt r8.w, l(0.000000), r8.w
 145:   movc r8.w, r8.w, r3.x, r2.x
 146:   mad r10.w, r6.z, r10.w, l(0.500000)
 147:   ge r11.x, r10.w, -r10.w
 148:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 149:   mul r10.w, r10.w, r11.x
 150:   frc r10.w, r10.w
 151:   mul r10.w, r10.w, r11.x
 152:   ge r8.w, r8.w, r10.w
 153:   and r8.w, r8.w, l(0x3f800000)
 154:   movc r8.w, r5.w, r8.w, r9.w
 155:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 156:   mul r11.xyz, r7.wwww, r11.xyzx
 157:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 158:   mul r11.xyz, r11.xyzx, r12.xyzx
 159:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 160:   iadd r6.y, r6.y, l(1)
 161: endloop 
 162: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 163: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 164: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 165: max r2.xyz, r2.xyzx, r3.yzwy
 166: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 167: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 168: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 169: mov o0.w, r0.w
 170: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 184 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mov o0.w, r0.w
 276: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 186 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 276: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 277: mov o0.w, r0.w
 278: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 234 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], immediateIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb3[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb3[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb3[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 220: min r4.w, cb2[11].z, l(4.000000)
 221: add r5.x, cb4[9].w, -cb4[10].x
 222: add r5.y, cb4[9].w, cb4[10].x
 223: add r5.y, -r5.x, r5.y
 224: add r4.z, r4.z, -r5.x
 225: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 226: mul_sat r4.z, r4.z, r5.y
 227: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 228: mul r4.z, r4.z, r4.z
 229: mul r4.z, r4.z, r5.z
 230: mul r4.z, r1.w, r4.z
 231: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 232: mad r6.x, r4.z, l(0.500000), l(0.500000)
 233: movc r4.z, r5.z, r6.x, r4.z
 234: ne r6.x, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 242: add r6.w, -cb0[6].y, cb2[1].y
 243: lt r6.w, r6.w, l(0.000000)
 244: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 245: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 246: mul r7.x, r6.w, r7.x
 247: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 248: mul r6.y, r6.w, r6.y
 249: lt r6.y, l(0.000000), r6.y
 250: movc r6.y, r6.y, r3.x, r2.x
 251: ge r6.z, cb4[10].z, l(1.000000)
 252: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 253: mad r6.w, r6.z, r7.x, l(0.500000)
 254: ge r7.x, r6.w, -r6.w
 255: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 256: mul r6.w, r6.w, r7.x
 257: frc r6.w, r6.w
 258: mul r6.w, r6.w, r7.x
 259: ge r6.y, r6.y, r6.w
 260: and r6.y, r6.y, l(0x3f800000)
 261: movc r4.z, r5.w, r6.y, r4.z
 262: add r4.x, r4.x, l(-1.000000)
 263: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 264: movc r4.x, r4.y, l(1.000000), r4.x
 265: mul r4.x, r4.x, r4.z
 266: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 267: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 268: mul r4.xyz, r4.wwww, r4.xyzx
 269: mov_sat r8.xyz, cb0[7].xyzx
 270: min r4.w, cb0[11].x, cb2[11].y
 271: ftoi r4.w, r4.w
 272: mov r10.xyz, l(0,0,0,0)
 273: mov r6.y, l(0)
 274: loop 
 275:   ige r6.w, r6.y, r4.w
 276:   breakc_nz r6.w
 277:   ushr r6.w, r6.y, l(2)
 278:   and r7.w, r6.y, l(3)
 279:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 280:   ftoi r6.w, r6.w
 281:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 282:   dp3 r7.w, r11.xyzx, r11.xyzx
 283:   max r7.w, r7.w, l(0.000061)
 284:   rsq r8.w, r7.w
 285:   mul r11.xzw, r8.wwww, r11.xxyz
 286:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 287:   mul r7.w, r7.w, cb1[r6.w + 512].x
 288:   mad r7.w, -r7.w, r7.w, l(1.000000)
 289:   max r7.w, r7.w, l(0.000000)
 290:   mul r7.w, r7.w, r7.w
 291:   mul r7.w, r7.w, r9.w
 292:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 293:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 294:   mul r9.w, r9.w, r9.w
 295:   mul r7.w, r7.w, r9.w
 296:   dp3 r9.w, r2.yzwy, r11.xzwx
 297:   min r7.w, r7.w, l(4.000000)
 298:   add r9.w, -r5.x, r9.w
 299:   mul_sat r9.w, r5.y, r9.w
 300:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 301:   mul r9.w, r9.w, r9.w
 302:   mul r9.w, r9.w, r10.w
 303:   mul r9.w, r1.w, r9.w
 304:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 305:   movc r9.w, r5.z, r10.w, r9.w
 306:   dp2 r12.x, r11.wxww, r9.xyxx
 307:   dp2 r12.y, r11.wxww, r9.yzyy
 308:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 309:   mad r8.w, -r11.y, r8.w, cb2[1].y
 310:   lt r8.w, r8.w, l(0.000000)
 311:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 312:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 313:   mul r10.w, r8.w, r10.w
 314:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 315:   mul r8.w, r8.w, r11.x
 316:   lt r8.w, l(0.000000), r8.w
 317:   movc r8.w, r8.w, r3.x, r2.x
 318:   mad r10.w, r6.z, r10.w, l(0.500000)
 319:   ge r11.x, r10.w, -r10.w
 320:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 321:   mul r10.w, r10.w, r11.x
 322:   frc r10.w, r10.w
 323:   mul r10.w, r10.w, r11.x
 324:   ge r8.w, r8.w, r10.w
 325:   and r8.w, r8.w, l(0x3f800000)
 326:   movc r8.w, r5.w, r8.w, r9.w
 327:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 328:   mul r11.xyz, r7.wwww, r11.xyzx
 329:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 330:   mul r11.xyz, r11.xyzx, r12.xyzx
 331:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 332:   iadd r6.y, r6.y, l(1)
 333: endloop 
 334: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 335: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 336: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 337: max r2.xyz, r2.xyzx, r3.yzwy
 338: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 339: mov o0.w, r0.w
 340: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 236 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], immediateIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb3[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb3[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb3[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 220: min r4.w, cb2[11].z, l(4.000000)
 221: add r5.x, cb4[9].w, -cb4[10].x
 222: add r5.y, cb4[9].w, cb4[10].x
 223: add r5.y, -r5.x, r5.y
 224: add r4.z, r4.z, -r5.x
 225: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 226: mul_sat r4.z, r4.z, r5.y
 227: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 228: mul r4.z, r4.z, r4.z
 229: mul r4.z, r4.z, r5.z
 230: mul r4.z, r1.w, r4.z
 231: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 232: mad r6.x, r4.z, l(0.500000), l(0.500000)
 233: movc r4.z, r5.z, r6.x, r4.z
 234: ne r6.x, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 242: add r6.w, -cb0[6].y, cb2[1].y
 243: lt r6.w, r6.w, l(0.000000)
 244: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 245: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 246: mul r7.x, r6.w, r7.x
 247: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 248: mul r6.y, r6.w, r6.y
 249: lt r6.y, l(0.000000), r6.y
 250: movc r6.y, r6.y, r3.x, r2.x
 251: ge r6.z, cb4[10].z, l(1.000000)
 252: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 253: mad r6.w, r6.z, r7.x, l(0.500000)
 254: ge r7.x, r6.w, -r6.w
 255: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 256: mul r6.w, r6.w, r7.x
 257: frc r6.w, r6.w
 258: mul r6.w, r6.w, r7.x
 259: ge r6.y, r6.y, r6.w
 260: and r6.y, r6.y, l(0x3f800000)
 261: movc r4.z, r5.w, r6.y, r4.z
 262: add r4.x, r4.x, l(-1.000000)
 263: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 264: movc r4.x, r4.y, l(1.000000), r4.x
 265: mul r4.x, r4.x, r4.z
 266: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 267: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 268: mul r4.xyz, r4.wwww, r4.xyzx
 269: mov_sat r8.xyz, cb0[7].xyzx
 270: min r4.w, cb0[11].x, cb2[11].y
 271: ftoi r4.w, r4.w
 272: mov r10.xyz, l(0,0,0,0)
 273: mov r6.y, l(0)
 274: loop 
 275:   ige r6.w, r6.y, r4.w
 276:   breakc_nz r6.w
 277:   ushr r6.w, r6.y, l(2)
 278:   and r7.w, r6.y, l(3)
 279:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 280:   ftoi r6.w, r6.w
 281:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 282:   dp3 r7.w, r11.xyzx, r11.xyzx
 283:   max r7.w, r7.w, l(0.000061)
 284:   rsq r8.w, r7.w
 285:   mul r11.xzw, r8.wwww, r11.xxyz
 286:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 287:   mul r7.w, r7.w, cb1[r6.w + 512].x
 288:   mad r7.w, -r7.w, r7.w, l(1.000000)
 289:   max r7.w, r7.w, l(0.000000)
 290:   mul r7.w, r7.w, r7.w
 291:   mul r7.w, r7.w, r9.w
 292:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 293:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 294:   mul r9.w, r9.w, r9.w
 295:   mul r7.w, r7.w, r9.w
 296:   dp3 r9.w, r2.yzwy, r11.xzwx
 297:   min r7.w, r7.w, l(4.000000)
 298:   add r9.w, -r5.x, r9.w
 299:   mul_sat r9.w, r5.y, r9.w
 300:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 301:   mul r9.w, r9.w, r9.w
 302:   mul r9.w, r9.w, r10.w
 303:   mul r9.w, r1.w, r9.w
 304:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 305:   movc r9.w, r5.z, r10.w, r9.w
 306:   dp2 r12.x, r11.wxww, r9.xyxx
 307:   dp2 r12.y, r11.wxww, r9.yzyy
 308:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 309:   mad r8.w, -r11.y, r8.w, cb2[1].y
 310:   lt r8.w, r8.w, l(0.000000)
 311:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 312:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 313:   mul r10.w, r8.w, r10.w
 314:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 315:   mul r8.w, r8.w, r11.x
 316:   lt r8.w, l(0.000000), r8.w
 317:   movc r8.w, r8.w, r3.x, r2.x
 318:   mad r10.w, r6.z, r10.w, l(0.500000)
 319:   ge r11.x, r10.w, -r10.w
 320:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 321:   mul r10.w, r10.w, r11.x
 322:   frc r10.w, r10.w
 323:   mul r10.w, r10.w, r11.x
 324:   ge r8.w, r8.w, r10.w
 325:   and r8.w, r8.w, l(0x3f800000)
 326:   movc r8.w, r5.w, r8.w, r9.w
 327:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 328:   mul r11.xyz, r7.wwww, r11.xyzx
 329:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 330:   mul r11.xyz, r11.xyzx, r12.xyzx
 331:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 332:   iadd r6.y, r6.y, l(1)
 333: endloop 
 334: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 335: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 336: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 337: max r2.xyz, r2.xyzx, r3.yzwy
 338: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 339: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 340: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 341: mov o0.w, r0.w
 342: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 74 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mov o0.w, r0.w
 104: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 76 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 104: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 105: mov o0.w, r0.w
 106: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 140 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  42: add r5.x, -cb3[27].x, l(1.000000)
  43: mad r4.w, r4.w, cb3[27].x, r5.x
  44: ge r5.x, l(0.000000), r5.z
  45: ge r5.y, r5.z, l(1.000000)
  46: or r5.x, r5.y, r5.x
  47: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  48: min r5.z, cb2[11].z, l(4.000000)
  49: add r5.w, cb4[9].w, -cb4[10].x
  50: add r6.x, cb4[9].w, cb4[10].x
  51: add r6.x, -r5.w, r6.x
  52: add r5.y, -r5.w, r5.y
  53: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  54: mul_sat r5.y, r5.y, r6.x
  55: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  56: mul r5.y, r5.y, r5.y
  57: mul r5.y, r5.y, r6.y
  58: mul r5.y, r1.w, r5.y
  59: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  60: mad r6.w, r5.y, l(0.500000), l(0.500000)
  61: movc r5.y, r6.y, r6.w, r5.y
  62: ne r6.w, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  70: add r7.z, -cb0[6].y, cb2[1].y
  71: lt r7.z, r7.z, l(0.000000)
  72: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  73: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  74: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  75: mul r7.xw, r7.zzzz, r7.xxxw
  76: lt r7.x, l(0.000000), r7.x
  77: movc r7.x, r7.x, r3.x, r2.x
  78: ge r7.y, cb4[10].z, l(1.000000)
  79: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  80: mad r7.z, r7.y, r7.w, l(0.500000)
  81: ge r7.w, r7.z, -r7.z
  82: movc r7.w, r7.w, l(1.000000), l(-1.000000)
  83: mul r7.z, r7.w, r7.z
  84: frc r7.z, r7.z
  85: mul r7.z, r7.z, r7.w
  86: ge r7.x, r7.x, r7.z
  87: and r7.x, r7.x, l(0x3f800000)
  88: movc r5.y, r6.z, r7.x, r5.y
  89: add r4.w, r4.w, l(-1.000000)
  90: mad r4.w, cb4[10].w, r4.w, l(1.000000)
  91: movc r4.w, r5.x, l(1.000000), r4.w
  92: mul r4.w, r4.w, r5.y
  93: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
  94: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
  95: mul r5.xyz, r5.zzzz, r8.xyzx
  96: mov_sat r8.xyz, cb0[7].xyzx
  97: min r4.w, cb0[11].x, cb2[11].y
  98: ftoi r4.w, r4.w
  99: mov r10.xyz, l(0,0,0,0)
 100: mov r8.w, l(0)
 101: loop 
 102:   ige r9.w, r8.w, r4.w
 103:   breakc_nz r9.w
 104:   ushr r9.w, r8.w, l(2)
 105:   and r10.w, r8.w, l(3)
 106:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 107:   ftoi r9.w, r9.w
 108:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 109:   dp3 r10.w, r11.xyzx, r11.xyzx
 110:   max r10.w, r10.w, l(0.000061)
 111:   rsq r11.w, r10.w
 112:   mul r12.xyz, r11.wwww, r11.xyzx
 113:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 114:   mul r10.w, r10.w, cb1[r9.w + 512].x
 115:   mad r10.w, -r10.w, r10.w, l(1.000000)
 116:   max r10.w, r10.w, l(0.000000)
 117:   mul r10.w, r10.w, r10.w
 118:   mul r10.w, r10.w, r11.x
 119:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 120:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 121:   mul r11.x, r11.x, r11.x
 122:   mul r10.w, r10.w, r11.x
 123:   ftoi r11.x, cb3[r9.w + 33].w
 124:   ige r11.z, r11.x, l(0)
 125:   if_nz r11.z
 126:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 127:     if_nz r11.z
 128:       round_z r11.z, cb3[r9.w + 33].w
 129:       add r11.z, r11.z, l(1.000000)
 130:       ftoi r11.x, r11.z
 131:     endif 
 132:     ishl r11.x, r11.x, l(2)
 133:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 134:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 135:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 136:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 137:     div r13.xyz, r13.xyzx, r13.wwww
 138:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 139:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 140:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 141:     ge r11.z, l(0.000000), r13.z
 142:     ge r12.w, r13.z, l(1.000000)
 143:     or r11.z, r11.z, r12.w
 144:     movc r11.x, r11.z, l(1.000000), r11.x
 145:   else 
 146:     mov r11.x, l(1.000000)
 147:   endif 
 148:   dp3 r11.z, r2.yzwy, r12.xyzx
 149:   min r10.w, r10.w, l(4.000000)
 150:   add r11.z, -r5.w, r11.z
 151:   mul_sat r11.z, r6.x, r11.z
 152:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 153:   mul r11.z, r11.z, r11.z
 154:   mul r11.z, r11.z, r12.y
 155:   mul r11.z, r1.w, r11.z
 156:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 157:   movc r11.z, r6.y, r12.y, r11.z
 158:   dp2 r13.x, r12.zxzz, r9.xyxx
 159:   dp2 r13.y, r12.zxzz, r9.yzyy
 160:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 161:   mad r11.y, -r11.y, r11.w, cb2[1].y
 162:   lt r11.y, r11.y, l(0.000000)
 163:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 164:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 165:   mul r11.w, r11.y, r11.w
 166:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 167:   mul r11.y, r11.y, r12.x
 168:   lt r11.y, l(0.000000), r11.y
 169:   movc r11.y, r11.y, r3.x, r2.x
 170:   mad r11.w, r7.y, r11.w, l(0.500000)
 171:   ge r12.x, r11.w, -r11.w
 172:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 173:   mul r11.w, r11.w, r12.x
 174:   frc r11.w, r11.w
 175:   mul r11.w, r11.w, r12.x
 176:   ge r11.y, r11.y, r11.w
 177:   and r11.y, r11.y, l(0x3f800000)
 178:   movc r11.y, r6.z, r11.y, r11.z
 179:   add r11.x, r11.x, l(-1.000000)
 180:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 181:   mul r11.x, r11.x, r11.y
 182:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 183:   mul r11.xyz, r10.wwww, r11.xyzx
 184:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 185:   mul r11.xyz, r11.xyzx, r12.xyzx
 186:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 187:   iadd r8.w, r8.w, l(1)
 188: endloop 
 189: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 190: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 191: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 192: max r2.xyz, r2.xyzx, r3.yzwy
 193: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 194: mov o0.w, r0.w
 195: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 142 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  42: add r5.x, -cb3[27].x, l(1.000000)
  43: mad r4.w, r4.w, cb3[27].x, r5.x
  44: ge r5.x, l(0.000000), r5.z
  45: ge r5.y, r5.z, l(1.000000)
  46: or r5.x, r5.y, r5.x
  47: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  48: min r5.z, cb2[11].z, l(4.000000)
  49: add r5.w, cb4[9].w, -cb4[10].x
  50: add r6.x, cb4[9].w, cb4[10].x
  51: add r6.x, -r5.w, r6.x
  52: add r5.y, -r5.w, r5.y
  53: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  54: mul_sat r5.y, r5.y, r6.x
  55: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  56: mul r5.y, r5.y, r5.y
  57: mul r5.y, r5.y, r6.y
  58: mul r5.y, r1.w, r5.y
  59: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  60: mad r6.w, r5.y, l(0.500000), l(0.500000)
  61: movc r5.y, r6.y, r6.w, r5.y
  62: ne r6.w, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  70: add r7.z, -cb0[6].y, cb2[1].y
  71: lt r7.z, r7.z, l(0.000000)
  72: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  73: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  74: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  75: mul r7.xw, r7.zzzz, r7.xxxw
  76: lt r7.x, l(0.000000), r7.x
  77: movc r7.x, r7.x, r3.x, r2.x
  78: ge r7.y, cb4[10].z, l(1.000000)
  79: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  80: mad r7.z, r7.y, r7.w, l(0.500000)
  81: ge r7.w, r7.z, -r7.z
  82: movc r7.w, r7.w, l(1.000000), l(-1.000000)
  83: mul r7.z, r7.w, r7.z
  84: frc r7.z, r7.z
  85: mul r7.z, r7.z, r7.w
  86: ge r7.x, r7.x, r7.z
  87: and r7.x, r7.x, l(0x3f800000)
  88: movc r5.y, r6.z, r7.x, r5.y
  89: add r4.w, r4.w, l(-1.000000)
  90: mad r4.w, cb4[10].w, r4.w, l(1.000000)
  91: movc r4.w, r5.x, l(1.000000), r4.w
  92: mul r4.w, r4.w, r5.y
  93: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
  94: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
  95: mul r5.xyz, r5.zzzz, r8.xyzx
  96: mov_sat r8.xyz, cb0[7].xyzx
  97: min r4.w, cb0[11].x, cb2[11].y
  98: ftoi r4.w, r4.w
  99: mov r10.xyz, l(0,0,0,0)
 100: mov r8.w, l(0)
 101: loop 
 102:   ige r9.w, r8.w, r4.w
 103:   breakc_nz r9.w
 104:   ushr r9.w, r8.w, l(2)
 105:   and r10.w, r8.w, l(3)
 106:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 107:   ftoi r9.w, r9.w
 108:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 109:   dp3 r10.w, r11.xyzx, r11.xyzx
 110:   max r10.w, r10.w, l(0.000061)
 111:   rsq r11.w, r10.w
 112:   mul r12.xyz, r11.wwww, r11.xyzx
 113:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 114:   mul r10.w, r10.w, cb1[r9.w + 512].x
 115:   mad r10.w, -r10.w, r10.w, l(1.000000)
 116:   max r10.w, r10.w, l(0.000000)
 117:   mul r10.w, r10.w, r10.w
 118:   mul r10.w, r10.w, r11.x
 119:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 120:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 121:   mul r11.x, r11.x, r11.x
 122:   mul r10.w, r10.w, r11.x
 123:   ftoi r11.x, cb3[r9.w + 33].w
 124:   ige r11.z, r11.x, l(0)
 125:   if_nz r11.z
 126:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 127:     if_nz r11.z
 128:       round_z r11.z, cb3[r9.w + 33].w
 129:       add r11.z, r11.z, l(1.000000)
 130:       ftoi r11.x, r11.z
 131:     endif 
 132:     ishl r11.x, r11.x, l(2)
 133:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 134:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 135:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 136:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 137:     div r13.xyz, r13.xyzx, r13.wwww
 138:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 139:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 140:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 141:     ge r11.z, l(0.000000), r13.z
 142:     ge r12.w, r13.z, l(1.000000)
 143:     or r11.z, r11.z, r12.w
 144:     movc r11.x, r11.z, l(1.000000), r11.x
 145:   else 
 146:     mov r11.x, l(1.000000)
 147:   endif 
 148:   dp3 r11.z, r2.yzwy, r12.xyzx
 149:   min r10.w, r10.w, l(4.000000)
 150:   add r11.z, -r5.w, r11.z
 151:   mul_sat r11.z, r6.x, r11.z
 152:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 153:   mul r11.z, r11.z, r11.z
 154:   mul r11.z, r11.z, r12.y
 155:   mul r11.z, r1.w, r11.z
 156:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 157:   movc r11.z, r6.y, r12.y, r11.z
 158:   dp2 r13.x, r12.zxzz, r9.xyxx
 159:   dp2 r13.y, r12.zxzz, r9.yzyy
 160:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 161:   mad r11.y, -r11.y, r11.w, cb2[1].y
 162:   lt r11.y, r11.y, l(0.000000)
 163:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 164:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 165:   mul r11.w, r11.y, r11.w
 166:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 167:   mul r11.y, r11.y, r12.x
 168:   lt r11.y, l(0.000000), r11.y
 169:   movc r11.y, r11.y, r3.x, r2.x
 170:   mad r11.w, r7.y, r11.w, l(0.500000)
 171:   ge r12.x, r11.w, -r11.w
 172:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 173:   mul r11.w, r11.w, r12.x
 174:   frc r11.w, r11.w
 175:   mul r11.w, r11.w, r12.x
 176:   ge r11.y, r11.y, r11.w
 177:   and r11.y, r11.y, l(0x3f800000)
 178:   movc r11.y, r6.z, r11.y, r11.z
 179:   add r11.x, r11.x, l(-1.000000)
 180:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 181:   mul r11.x, r11.x, r11.y
 182:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 183:   mul r11.xyz, r10.wwww, r11.xyzx
 184:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 185:   mul r11.xyz, r11.xyzx, r12.xyzx
 186:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 187:   iadd r8.w, r8.w, l(1)
 188: endloop 
 189: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 190: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 191: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 192: max r2.xyz, r2.xyzx, r3.yzwy
 193: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 194: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 195: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 196: mov o0.w, r0.w
 197: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 184 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mov o0.w, r0.w
 276: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 186 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 276: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 277: mov o0.w, r0.w
 278: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 360 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  46:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  47:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  48:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  49:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  50:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  51:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.w, cb3[27].y, l(2.000000)
  54:     if_nz r5.w
  55:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r6.xy, r6.xyxx
  57:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  58:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r8.xyzw, r7.xxzz, r7.xxzz
  60:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  62:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  65:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  67:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r10.z, r9.x
  75:       mov r10.w, r6.z
  76:       mov r8.z, r11.x
  77:       mov r8.w, r7.x
  78:       add r12.xyzw, r8.zwxz, r10.zwxz
  79:       mov r9.z, r10.y
  80:       mov r9.w, r6.w
  81:       mov r11.z, r8.y
  82:       mov r11.w, r7.z
  83:       add r7.xyz, r9.zywz, r11.zywz
  84:       div r8.xyz, r8.xzwx, r12.zwyz
  85:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r9.xyz, r11.zywz, r7.xyzx
  87:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
  89:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
  90:       mov r8.w, r9.x
  91:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
  92:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
  93:       mov r9.w, r8.y
  94:       mov r8.yw, r9.yyyz
  95:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
  96:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
  97:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
  98:       mul r13.xyzw, r7.xxxy, r12.zwyz
  99:       mul r14.xyzw, r7.yyzz, r12.xyzw
 100:       mul r5.w, r7.z, r12.y
 101:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 102:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 103:       mul r6.y, r6.y, r13.y
 104:       mad r6.x, r13.x, r6.x, r6.y
 105:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 106:       mad r6.x, r13.z, r6.y, r6.x
 107:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 108:       mad r6.x, r13.w, r6.y, r6.x
 109:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 110:       mad r6.x, r14.x, r6.y, r6.x
 111:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 112:       mad r6.x, r14.y, r6.y, r6.x
 113:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 114:       mad r6.x, r14.z, r6.y, r6.x
 115:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 116:       mad r6.x, r14.w, r6.y, r6.x
 117:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 118:       mad r4.w, r5.w, r6.y, r6.x
 119:     else 
 120:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r6.xy, r6.xyxx
 122:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 123:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r8.xyzw, r7.xxzz, r7.xxzz
 125:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 127:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 130:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 132:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r10.z, r7.y, l(0.081632)
 135:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r10.x, r11.y
 138:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r8.y, r7.x
 141:       mov r8.w, r9.y
 142:       add r10.xyzw, r8.xyzw, r10.xyzw
 143:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r9.y, r7.y
 146:       add r7.xyzw, r9.xyzw, r11.xyzw
 147:       div r8.xyzw, r8.xyzw, r10.xyzw
 148:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r9.xyzw, r9.xyzw, r7.xyzw
 150:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 152:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 153:       mov r11.xzw, r8.yyzw
 154:       mov r11.y, r9.x
 155:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 156:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 157:       mov r8.y, r11.y
 158:       mov r11.y, r9.z
 159:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 160:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 161:       mov r8.z, r11.y
 162:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 163:       mov r11.y, r9.w
 164:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 165:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 166:       mov r8.w, r11.y
 167:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 168:       mov r9.xzw, r11.xxzw
 169:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 170:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 171:       mov r9.x, r8.x
 172:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 173:       mul r17.xyzw, r7.xxxx, r10.xyzw
 174:       mul r18.xyzw, r7.yyyy, r10.xyzw
 175:       mul r19.xyzw, r7.zzzz, r10.xyzw
 176:       mul r7.xyzw, r7.wwww, r10.xyzw
 177:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 178:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 179:       mul r8.x, r8.x, r17.y
 180:       mad r5.w, r17.x, r5.w, r8.x
 181:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 182:       mad r5.w, r17.z, r6.z, r5.w
 183:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 184:       mad r5.w, r17.w, r6.z, r5.w
 185:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 186:       mad r5.w, r18.x, r6.z, r5.w
 187:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 188:       mad r5.w, r18.y, r6.z, r5.w
 189:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 190:       mad r5.w, r18.z, r6.z, r5.w
 191:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 192:       mad r5.w, r18.w, r6.z, r5.w
 193:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 194:       mad r5.w, r19.x, r6.z, r5.w
 195:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 196:       mad r5.w, r19.y, r6.z, r5.w
 197:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 198:       mad r5.w, r19.z, r6.z, r5.w
 199:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 200:       mad r5.w, r19.w, r6.z, r5.w
 201:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 202:       mad r5.w, r7.x, r6.z, r5.w
 203:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 204:       mad r5.w, r7.y, r6.z, r5.w
 205:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 206:       mad r5.w, r7.z, r6.z, r5.w
 207:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 208:       mad r4.w, r7.w, r6.x, r5.w
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 213: endif 
 214: add r5.x, -cb3[27].x, l(1.000000)
 215: mad r4.w, r4.w, cb3[27].x, r5.x
 216: ge r5.x, l(0.000000), r5.z
 217: ge r5.y, r5.z, l(1.000000)
 218: or r5.x, r5.y, r5.x
 219: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 220: min r5.z, cb2[11].z, l(4.000000)
 221: add r5.w, cb4[9].w, -cb4[10].x
 222: add r6.x, cb4[9].w, cb4[10].x
 223: add r6.x, -r5.w, r6.x
 224: add r5.y, -r5.w, r5.y
 225: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 226: mul_sat r5.y, r5.y, r6.x
 227: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 228: mul r5.y, r5.y, r5.y
 229: mul r5.y, r5.y, r6.y
 230: mul r5.y, r1.w, r5.y
 231: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 232: mad r6.w, r5.y, l(0.500000), l(0.500000)
 233: movc r5.y, r6.y, r6.w, r5.y
 234: ne r6.w, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 242: add r7.z, -cb0[6].y, cb2[1].y
 243: lt r7.z, r7.z, l(0.000000)
 244: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 245: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 246: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 247: mul r7.xw, r7.zzzz, r7.xxxw
 248: lt r7.x, l(0.000000), r7.x
 249: movc r7.x, r7.x, r3.x, r2.x
 250: ge r7.y, cb4[10].z, l(1.000000)
 251: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 252: mad r7.z, r7.y, r7.w, l(0.500000)
 253: ge r7.w, r7.z, -r7.z
 254: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 255: mul r7.z, r7.w, r7.z
 256: frc r7.z, r7.z
 257: mul r7.z, r7.z, r7.w
 258: ge r7.x, r7.x, r7.z
 259: and r7.x, r7.x, l(0x3f800000)
 260: movc r5.y, r6.z, r7.x, r5.y
 261: add r4.w, r4.w, l(-1.000000)
 262: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 263: movc r4.w, r5.x, l(1.000000), r4.w
 264: mul r4.w, r4.w, r5.y
 265: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 266: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 267: mul r5.xyz, r5.zzzz, r8.xyzx
 268: mov_sat r8.xyz, cb0[7].xyzx
 269: min r4.w, cb0[11].x, cb2[11].y
 270: ftoi r4.w, r4.w
 271: mov r10.xyz, l(0,0,0,0)
 272: mov r8.w, l(0)
 273: loop 
 274:   ige r9.w, r8.w, r4.w
 275:   breakc_nz r9.w
 276:   ushr r9.w, r8.w, l(2)
 277:   and r10.w, r8.w, l(3)
 278:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 279:   ftoi r9.w, r9.w
 280:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 281:   dp3 r10.w, r11.xyzx, r11.xyzx
 282:   max r10.w, r10.w, l(0.000061)
 283:   rsq r11.w, r10.w
 284:   mul r12.xyz, r11.wwww, r11.xyzx
 285:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 286:   mul r10.w, r10.w, cb1[r9.w + 512].x
 287:   mad r10.w, -r10.w, r10.w, l(1.000000)
 288:   max r10.w, r10.w, l(0.000000)
 289:   mul r10.w, r10.w, r10.w
 290:   mul r10.w, r10.w, r11.x
 291:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 292:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 293:   mul r11.x, r11.x, r11.x
 294:   mul r10.w, r10.w, r11.x
 295:   ftoi r11.x, cb3[r9.w + 33].w
 296:   ige r11.z, r11.x, l(0)
 297:   if_nz r11.z
 298:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 299:     if_nz r11.z
 300:       round_z r11.z, cb3[r9.w + 33].w
 301:       add r11.z, r11.z, l(1.000000)
 302:       ftoi r11.x, r11.z
 303:     endif 
 304:     ishl r11.x, r11.x, l(2)
 305:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 306:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 307:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 308:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 309:     div r13.xyz, r13.xyzx, r13.wwww
 310:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 311:     if_nz r11.x
 312:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 313:       if_nz r11.x
 314:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 315:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 316:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 317:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 318:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 319:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 320:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 321:       else 
 322:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 323:         if_nz r11.z
 324:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 325:           round_ni r14.xy, r14.xyxx
 326:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 327:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 328:           mul r16.xyzw, r15.xxzz, r15.xxzz
 329:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 330:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 331:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 332:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 333:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 334:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 335:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 336:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 337:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 338:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 339:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 340:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 341:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 342:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 343:           mov r18.z, r17.x
 344:           mov r18.w, r14.z
 345:           mov r16.z, r19.x
 346:           mov r16.w, r15.x
 347:           add r20.xyzw, r16.zwxz, r18.zwxz
 348:           mov r17.z, r18.y
 349:           mov r17.w, r14.w
 350:           mov r19.z, r16.y
 351:           mov r19.w, r15.z
 352:           add r15.xyz, r17.zywz, r19.zywz
 353:           div r16.xyz, r16.xzwx, r20.zwyz
 354:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 355:           div r17.xyz, r19.zywz, r15.xyzx
 356:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 357:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 358:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 359:           mov r16.w, r17.x
 360:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 361:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 362:           mov r17.w, r16.y
 363:           mov r16.yw, r17.yyyz
 364:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 365:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 366:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 367:           mul r21.xyzw, r15.xxxy, r20.zwyz
 368:           mul r22.xyzw, r15.yyzz, r20.xyzw
 369:           mul r11.z, r15.z, r20.y
 370:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 371:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 372:           mul r13.w, r13.w, r21.y
 373:           mad r12.w, r21.x, r12.w, r13.w
 374:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 375:           mad r12.w, r21.z, r13.w, r12.w
 376:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 377:           mad r12.w, r21.w, r13.w, r12.w
 378:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 379:           mad r12.w, r22.x, r13.w, r12.w
 380:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 381:           mad r12.w, r22.y, r13.w, r12.w
 382:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 383:           mad r12.w, r22.z, r13.w, r12.w
 384:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 385:           mad r12.w, r22.w, r13.w, r12.w
 386:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 387:           mad r11.x, r11.z, r13.w, r12.w
 388:         else 
 389:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 390:           round_ni r14.xy, r14.xyxx
 391:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 392:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 393:           mul r16.xyzw, r15.xxzz, r15.xxzz
 394:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 395:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 396:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 397:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 398:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 399:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 400:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 401:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 402:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 403:           mul r18.z, r15.y, l(0.081632)
 404:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 405:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 406:           mov r18.x, r19.y
 407:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 408:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 409:           mov r16.y, r15.x
 410:           mov r16.w, r17.y
 411:           add r18.xyzw, r16.xyzw, r18.xyzw
 412:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 413:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 414:           mov r17.y, r15.y
 415:           add r15.xyzw, r17.xyzw, r19.xyzw
 416:           div r16.xyzw, r16.xyzw, r18.xyzw
 417:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 418:           div r17.xyzw, r17.xyzw, r15.xyzw
 419:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 420:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 421:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 422:           mov r19.xzw, r16.yyzw
 423:           mov r19.y, r17.x
 424:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 425:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 426:           mov r16.y, r19.y
 427:           mov r19.y, r17.z
 428:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 429:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 430:           mov r16.z, r19.y
 431:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 432:           mov r19.y, r17.w
 433:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 434:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 435:           mov r16.w, r19.y
 436:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 437:           mov r17.xzw, r19.xxzw
 438:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 439:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 440:           mov r17.x, r16.x
 441:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 442:           mul r25.xyzw, r15.xxxx, r18.xyzw
 443:           mul r26.xyzw, r15.yyyy, r18.xyzw
 444:           mul r27.xyzw, r15.zzzz, r18.xyzw
 445:           mul r15.xyzw, r15.wwww, r18.xyzw
 446:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 447:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 448:           mul r12.w, r12.w, r25.y
 449:           mad r11.z, r25.x, r11.z, r12.w
 450:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 451:           mad r11.z, r25.z, r12.w, r11.z
 452:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 453:           mad r11.z, r25.w, r12.w, r11.z
 454:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 455:           mad r11.z, r26.x, r12.w, r11.z
 456:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 457:           mad r11.z, r26.y, r12.w, r11.z
 458:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 459:           mad r11.z, r26.z, r12.w, r11.z
 460:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 461:           mad r11.z, r26.w, r12.w, r11.z
 462:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 463:           mad r11.z, r27.x, r12.w, r11.z
 464:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 465:           mad r11.z, r27.y, r12.w, r11.z
 466:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 467:           mad r11.z, r27.z, r12.w, r11.z
 468:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 469:           mad r11.z, r27.w, r12.w, r11.z
 470:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 471:           mad r11.z, r15.x, r12.w, r11.z
 472:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 473:           mad r11.z, r15.y, r12.w, r11.z
 474:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 475:           mad r11.z, r15.z, r12.w, r11.z
 476:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 477:           mad r11.x, r15.w, r12.w, r11.z
 478:         endif 
 479:       endif 
 480:     else 
 481:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 482:     endif 
 483:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 484:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 485:     ge r11.z, l(0.000000), r13.z
 486:     ge r12.w, r13.z, l(1.000000)
 487:     or r11.z, r11.z, r12.w
 488:     movc r11.x, r11.z, l(1.000000), r11.x
 489:   else 
 490:     mov r11.x, l(1.000000)
 491:   endif 
 492:   dp3 r11.z, r2.yzwy, r12.xyzx
 493:   min r10.w, r10.w, l(4.000000)
 494:   add r11.z, -r5.w, r11.z
 495:   mul_sat r11.z, r6.x, r11.z
 496:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 497:   mul r11.z, r11.z, r11.z
 498:   mul r11.z, r11.z, r12.y
 499:   mul r11.z, r1.w, r11.z
 500:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 501:   movc r11.z, r6.y, r12.y, r11.z
 502:   dp2 r13.x, r12.zxzz, r9.xyxx
 503:   dp2 r13.y, r12.zxzz, r9.yzyy
 504:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 505:   mad r11.y, -r11.y, r11.w, cb2[1].y
 506:   lt r11.y, r11.y, l(0.000000)
 507:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 508:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 509:   mul r11.w, r11.y, r11.w
 510:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 511:   mul r11.y, r11.y, r12.x
 512:   lt r11.y, l(0.000000), r11.y
 513:   movc r11.y, r11.y, r3.x, r2.x
 514:   mad r11.w, r7.y, r11.w, l(0.500000)
 515:   ge r12.x, r11.w, -r11.w
 516:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 517:   mul r11.w, r11.w, r12.x
 518:   frc r11.w, r11.w
 519:   mul r11.w, r11.w, r12.x
 520:   ge r11.y, r11.y, r11.w
 521:   and r11.y, r11.y, l(0x3f800000)
 522:   movc r11.y, r6.z, r11.y, r11.z
 523:   add r11.x, r11.x, l(-1.000000)
 524:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 525:   mul r11.x, r11.x, r11.y
 526:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 527:   mul r11.xyz, r10.wwww, r11.xyzx
 528:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 529:   mul r11.xyz, r11.xyzx, r12.xyzx
 530:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 531:   iadd r8.w, r8.w, l(1)
 532: endloop 
 533: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 534: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 535: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 536: max r2.xyz, r2.xyzx, r3.yzwy
 537: mad o0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 538: mov o0.w, r0.w
 539: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 362 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[12], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  46:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  47:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  48:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  49:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  50:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  51:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.w, cb3[27].y, l(2.000000)
  54:     if_nz r5.w
  55:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r6.xy, r6.xyxx
  57:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  58:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r8.xyzw, r7.xxzz, r7.xxzz
  60:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  62:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  65:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  67:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r10.z, r9.x
  75:       mov r10.w, r6.z
  76:       mov r8.z, r11.x
  77:       mov r8.w, r7.x
  78:       add r12.xyzw, r8.zwxz, r10.zwxz
  79:       mov r9.z, r10.y
  80:       mov r9.w, r6.w
  81:       mov r11.z, r8.y
  82:       mov r11.w, r7.z
  83:       add r7.xyz, r9.zywz, r11.zywz
  84:       div r8.xyz, r8.xzwx, r12.zwyz
  85:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r9.xyz, r11.zywz, r7.xyzx
  87:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
  89:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
  90:       mov r8.w, r9.x
  91:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
  92:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
  93:       mov r9.w, r8.y
  94:       mov r8.yw, r9.yyyz
  95:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
  96:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
  97:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
  98:       mul r13.xyzw, r7.xxxy, r12.zwyz
  99:       mul r14.xyzw, r7.yyzz, r12.xyzw
 100:       mul r5.w, r7.z, r12.y
 101:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 102:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 103:       mul r6.y, r6.y, r13.y
 104:       mad r6.x, r13.x, r6.x, r6.y
 105:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 106:       mad r6.x, r13.z, r6.y, r6.x
 107:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 108:       mad r6.x, r13.w, r6.y, r6.x
 109:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 110:       mad r6.x, r14.x, r6.y, r6.x
 111:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 112:       mad r6.x, r14.y, r6.y, r6.x
 113:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 114:       mad r6.x, r14.z, r6.y, r6.x
 115:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 116:       mad r6.x, r14.w, r6.y, r6.x
 117:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 118:       mad r4.w, r5.w, r6.y, r6.x
 119:     else 
 120:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r6.xy, r6.xyxx
 122:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 123:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r8.xyzw, r7.xxzz, r7.xxzz
 125:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 127:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 130:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 132:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r10.z, r7.y, l(0.081632)
 135:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r10.x, r11.y
 138:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r8.y, r7.x
 141:       mov r8.w, r9.y
 142:       add r10.xyzw, r8.xyzw, r10.xyzw
 143:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r9.y, r7.y
 146:       add r7.xyzw, r9.xyzw, r11.xyzw
 147:       div r8.xyzw, r8.xyzw, r10.xyzw
 148:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r9.xyzw, r9.xyzw, r7.xyzw
 150:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 152:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 153:       mov r11.xzw, r8.yyzw
 154:       mov r11.y, r9.x
 155:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 156:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 157:       mov r8.y, r11.y
 158:       mov r11.y, r9.z
 159:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 160:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 161:       mov r8.z, r11.y
 162:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 163:       mov r11.y, r9.w
 164:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 165:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 166:       mov r8.w, r11.y
 167:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 168:       mov r9.xzw, r11.xxzw
 169:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 170:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 171:       mov r9.x, r8.x
 172:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 173:       mul r17.xyzw, r7.xxxx, r10.xyzw
 174:       mul r18.xyzw, r7.yyyy, r10.xyzw
 175:       mul r19.xyzw, r7.zzzz, r10.xyzw
 176:       mul r7.xyzw, r7.wwww, r10.xyzw
 177:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 178:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 179:       mul r8.x, r8.x, r17.y
 180:       mad r5.w, r17.x, r5.w, r8.x
 181:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 182:       mad r5.w, r17.z, r6.z, r5.w
 183:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 184:       mad r5.w, r17.w, r6.z, r5.w
 185:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 186:       mad r5.w, r18.x, r6.z, r5.w
 187:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 188:       mad r5.w, r18.y, r6.z, r5.w
 189:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 190:       mad r5.w, r18.z, r6.z, r5.w
 191:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 192:       mad r5.w, r18.w, r6.z, r5.w
 193:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 194:       mad r5.w, r19.x, r6.z, r5.w
 195:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 196:       mad r5.w, r19.y, r6.z, r5.w
 197:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 198:       mad r5.w, r19.z, r6.z, r5.w
 199:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 200:       mad r5.w, r19.w, r6.z, r5.w
 201:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 202:       mad r5.w, r7.x, r6.z, r5.w
 203:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 204:       mad r5.w, r7.y, r6.z, r5.w
 205:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 206:       mad r5.w, r7.z, r6.z, r5.w
 207:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 208:       mad r4.w, r7.w, r6.x, r5.w
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 213: endif 
 214: add r5.x, -cb3[27].x, l(1.000000)
 215: mad r4.w, r4.w, cb3[27].x, r5.x
 216: ge r5.x, l(0.000000), r5.z
 217: ge r5.y, r5.z, l(1.000000)
 218: or r5.x, r5.y, r5.x
 219: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 220: min r5.z, cb2[11].z, l(4.000000)
 221: add r5.w, cb4[9].w, -cb4[10].x
 222: add r6.x, cb4[9].w, cb4[10].x
 223: add r6.x, -r5.w, r6.x
 224: add r5.y, -r5.w, r5.y
 225: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 226: mul_sat r5.y, r5.y, r6.x
 227: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 228: mul r5.y, r5.y, r5.y
 229: mul r5.y, r5.y, r6.y
 230: mul r5.y, r1.w, r5.y
 231: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 232: mad r6.w, r5.y, l(0.500000), l(0.500000)
 233: movc r5.y, r6.y, r6.w, r5.y
 234: ne r6.w, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 242: add r7.z, -cb0[6].y, cb2[1].y
 243: lt r7.z, r7.z, l(0.000000)
 244: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 245: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 246: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 247: mul r7.xw, r7.zzzz, r7.xxxw
 248: lt r7.x, l(0.000000), r7.x
 249: movc r7.x, r7.x, r3.x, r2.x
 250: ge r7.y, cb4[10].z, l(1.000000)
 251: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 252: mad r7.z, r7.y, r7.w, l(0.500000)
 253: ge r7.w, r7.z, -r7.z
 254: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 255: mul r7.z, r7.w, r7.z
 256: frc r7.z, r7.z
 257: mul r7.z, r7.z, r7.w
 258: ge r7.x, r7.x, r7.z
 259: and r7.x, r7.x, l(0x3f800000)
 260: movc r5.y, r6.z, r7.x, r5.y
 261: add r4.w, r4.w, l(-1.000000)
 262: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 263: movc r4.w, r5.x, l(1.000000), r4.w
 264: mul r4.w, r4.w, r5.y
 265: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 266: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 267: mul r5.xyz, r5.zzzz, r8.xyzx
 268: mov_sat r8.xyz, cb0[7].xyzx
 269: min r4.w, cb0[11].x, cb2[11].y
 270: ftoi r4.w, r4.w
 271: mov r10.xyz, l(0,0,0,0)
 272: mov r8.w, l(0)
 273: loop 
 274:   ige r9.w, r8.w, r4.w
 275:   breakc_nz r9.w
 276:   ushr r9.w, r8.w, l(2)
 277:   and r10.w, r8.w, l(3)
 278:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 279:   ftoi r9.w, r9.w
 280:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 281:   dp3 r10.w, r11.xyzx, r11.xyzx
 282:   max r10.w, r10.w, l(0.000061)
 283:   rsq r11.w, r10.w
 284:   mul r12.xyz, r11.wwww, r11.xyzx
 285:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 286:   mul r10.w, r10.w, cb1[r9.w + 512].x
 287:   mad r10.w, -r10.w, r10.w, l(1.000000)
 288:   max r10.w, r10.w, l(0.000000)
 289:   mul r10.w, r10.w, r10.w
 290:   mul r10.w, r10.w, r11.x
 291:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 292:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 293:   mul r11.x, r11.x, r11.x
 294:   mul r10.w, r10.w, r11.x
 295:   ftoi r11.x, cb3[r9.w + 33].w
 296:   ige r11.z, r11.x, l(0)
 297:   if_nz r11.z
 298:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 299:     if_nz r11.z
 300:       round_z r11.z, cb3[r9.w + 33].w
 301:       add r11.z, r11.z, l(1.000000)
 302:       ftoi r11.x, r11.z
 303:     endif 
 304:     ishl r11.x, r11.x, l(2)
 305:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 306:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 307:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 308:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 309:     div r13.xyz, r13.xyzx, r13.wwww
 310:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 311:     if_nz r11.x
 312:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 313:       if_nz r11.x
 314:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 315:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 316:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 317:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 318:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 319:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 320:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 321:       else 
 322:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 323:         if_nz r11.z
 324:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 325:           round_ni r14.xy, r14.xyxx
 326:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 327:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 328:           mul r16.xyzw, r15.xxzz, r15.xxzz
 329:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 330:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 331:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 332:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 333:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 334:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 335:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 336:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 337:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 338:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 339:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 340:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 341:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 342:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 343:           mov r18.z, r17.x
 344:           mov r18.w, r14.z
 345:           mov r16.z, r19.x
 346:           mov r16.w, r15.x
 347:           add r20.xyzw, r16.zwxz, r18.zwxz
 348:           mov r17.z, r18.y
 349:           mov r17.w, r14.w
 350:           mov r19.z, r16.y
 351:           mov r19.w, r15.z
 352:           add r15.xyz, r17.zywz, r19.zywz
 353:           div r16.xyz, r16.xzwx, r20.zwyz
 354:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 355:           div r17.xyz, r19.zywz, r15.xyzx
 356:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 357:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 358:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 359:           mov r16.w, r17.x
 360:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 361:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 362:           mov r17.w, r16.y
 363:           mov r16.yw, r17.yyyz
 364:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 365:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 366:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 367:           mul r21.xyzw, r15.xxxy, r20.zwyz
 368:           mul r22.xyzw, r15.yyzz, r20.xyzw
 369:           mul r11.z, r15.z, r20.y
 370:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 371:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 372:           mul r13.w, r13.w, r21.y
 373:           mad r12.w, r21.x, r12.w, r13.w
 374:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 375:           mad r12.w, r21.z, r13.w, r12.w
 376:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 377:           mad r12.w, r21.w, r13.w, r12.w
 378:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 379:           mad r12.w, r22.x, r13.w, r12.w
 380:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 381:           mad r12.w, r22.y, r13.w, r12.w
 382:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 383:           mad r12.w, r22.z, r13.w, r12.w
 384:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 385:           mad r12.w, r22.w, r13.w, r12.w
 386:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 387:           mad r11.x, r11.z, r13.w, r12.w
 388:         else 
 389:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 390:           round_ni r14.xy, r14.xyxx
 391:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 392:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 393:           mul r16.xyzw, r15.xxzz, r15.xxzz
 394:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 395:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 396:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 397:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 398:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 399:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 400:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 401:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 402:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 403:           mul r18.z, r15.y, l(0.081632)
 404:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 405:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 406:           mov r18.x, r19.y
 407:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 408:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 409:           mov r16.y, r15.x
 410:           mov r16.w, r17.y
 411:           add r18.xyzw, r16.xyzw, r18.xyzw
 412:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 413:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 414:           mov r17.y, r15.y
 415:           add r15.xyzw, r17.xyzw, r19.xyzw
 416:           div r16.xyzw, r16.xyzw, r18.xyzw
 417:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 418:           div r17.xyzw, r17.xyzw, r15.xyzw
 419:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 420:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 421:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 422:           mov r19.xzw, r16.yyzw
 423:           mov r19.y, r17.x
 424:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 425:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 426:           mov r16.y, r19.y
 427:           mov r19.y, r17.z
 428:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 429:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 430:           mov r16.z, r19.y
 431:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 432:           mov r19.y, r17.w
 433:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 434:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 435:           mov r16.w, r19.y
 436:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 437:           mov r17.xzw, r19.xxzw
 438:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 439:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 440:           mov r17.x, r16.x
 441:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 442:           mul r25.xyzw, r15.xxxx, r18.xyzw
 443:           mul r26.xyzw, r15.yyyy, r18.xyzw
 444:           mul r27.xyzw, r15.zzzz, r18.xyzw
 445:           mul r15.xyzw, r15.wwww, r18.xyzw
 446:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 447:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 448:           mul r12.w, r12.w, r25.y
 449:           mad r11.z, r25.x, r11.z, r12.w
 450:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 451:           mad r11.z, r25.z, r12.w, r11.z
 452:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 453:           mad r11.z, r25.w, r12.w, r11.z
 454:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 455:           mad r11.z, r26.x, r12.w, r11.z
 456:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 457:           mad r11.z, r26.y, r12.w, r11.z
 458:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 459:           mad r11.z, r26.z, r12.w, r11.z
 460:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 461:           mad r11.z, r26.w, r12.w, r11.z
 462:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 463:           mad r11.z, r27.x, r12.w, r11.z
 464:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 465:           mad r11.z, r27.y, r12.w, r11.z
 466:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 467:           mad r11.z, r27.z, r12.w, r11.z
 468:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 469:           mad r11.z, r27.w, r12.w, r11.z
 470:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 471:           mad r11.z, r15.x, r12.w, r11.z
 472:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 473:           mad r11.z, r15.y, r12.w, r11.z
 474:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 475:           mad r11.z, r15.z, r12.w, r11.z
 476:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 477:           mad r11.x, r15.w, r12.w, r11.z
 478:         endif 
 479:       endif 
 480:     else 
 481:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 482:     endif 
 483:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 484:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 485:     ge r11.z, l(0.000000), r13.z
 486:     ge r12.w, r13.z, l(1.000000)
 487:     or r11.z, r11.z, r12.w
 488:     movc r11.x, r11.z, l(1.000000), r11.x
 489:   else 
 490:     mov r11.x, l(1.000000)
 491:   endif 
 492:   dp3 r11.z, r2.yzwy, r12.xyzx
 493:   min r10.w, r10.w, l(4.000000)
 494:   add r11.z, -r5.w, r11.z
 495:   mul_sat r11.z, r6.x, r11.z
 496:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 497:   mul r11.z, r11.z, r11.z
 498:   mul r11.z, r11.z, r12.y
 499:   mul r11.z, r1.w, r11.z
 500:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 501:   movc r11.z, r6.y, r12.y, r11.z
 502:   dp2 r13.x, r12.zxzz, r9.xyxx
 503:   dp2 r13.y, r12.zxzz, r9.yzyy
 504:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 505:   mad r11.y, -r11.y, r11.w, cb2[1].y
 506:   lt r11.y, r11.y, l(0.000000)
 507:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 508:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 509:   mul r11.w, r11.y, r11.w
 510:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 511:   mul r11.y, r11.y, r12.x
 512:   lt r11.y, l(0.000000), r11.y
 513:   movc r11.y, r11.y, r3.x, r2.x
 514:   mad r11.w, r7.y, r11.w, l(0.500000)
 515:   ge r12.x, r11.w, -r11.w
 516:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 517:   mul r11.w, r11.w, r12.x
 518:   frc r11.w, r11.w
 519:   mul r11.w, r11.w, r12.x
 520:   ge r11.y, r11.y, r11.w
 521:   and r11.y, r11.y, l(0x3f800000)
 522:   movc r11.y, r6.z, r11.y, r11.z
 523:   add r11.x, r11.x, l(-1.000000)
 524:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 525:   mul r11.x, r11.x, r11.y
 526:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 527:   mul r11.xyz, r10.wwww, r11.xyzx
 528:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 529:   mul r11.xyz, r11.xyzx, r12.xyzx
 530:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 531:   iadd r8.w, r8.w, l(1)
 532: endloop 
 533: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 534: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 535: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 536: max r2.xyz, r2.xyzx, r3.yzwy
 537: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 538: add r0.xyz, r0.xyzx, -cb0[59].xyzx
 539: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 540: mov o0.w, r0.w
 541: ret 
// Approximately 0 instruction slots used


 }


 // Stats for Vertex shader:
 //        d3d11: 62 avg math (58..67)
 // Stats for Fragment shader:
 //        d3d11: 180 avg math (75..377), 5 texture, 9 avg branch (4..20)
 Pass {
  Name "Outline"
  Tags { "QUEUE"="Geometry" "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" "UniversalMaterialType"="Lit" }
  Cull Front
  //////////////////////////////////
  //                              //
  //      Compiled programs       //
  //                              //
  //////////////////////////////////
//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 58 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r0.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r0.xyzx
  46: mov o1.w, l(0)
  47: mul r2.xyzw, r0.yyyy, cb0[77].xyzw
  48: mad r2.xyzw, cb0[76].xyzw, r0.xxxx, r2.xyzw
  49: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r2.xyzw
  50: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  51: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  52: add r1.x, -r2.x, l(1.000000)
  53: add r1.x, r1.x, -cb2[13].y
  54: add r1.z, -cb2[13].y, cb2[13].z
  55: div_sat r1.x, r1.x, r1.z
  56: mul r1.z, cb2[0].x, l(0.030000)
  57: mad r1.x, cb2[13].x, r1.x, r1.z
  58: add r1.z, -r0.w, -r1.x
  59: div r1.x, -r1.x, cb0[21].z
  60: add r0.z, r0.z, r1.x
  61: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  62: mul r1.x, r0.w, r1.x
  63: mov o3.xyw, r0.xyxw
  64: div r0.x, r1.x, -r1.z
  65: movc o3.z, r1.y, r0.x, r0.z
  66: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 75 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 104: mov o0.w, r0.w
 105: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 67 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r2.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r2.xyzx
  46: mul r0.x, r0.z, cb0[77].z
  47: mad r0.x, cb0[76].z, r0.y, r0.x
  48: mad r0.x, cb0[78].z, r0.w, r0.x
  49: add r0.x, r0.x, cb0[79].z
  50: div r0.x, r0.x, cb0[21].y
  51: add r0.x, -r0.x, l(1.000000)
  52: mul r0.x, r0.x, cb0[21].z
  53: max r0.x, r0.x, l(0.000000)
  54: mad_sat o1.w, r0.x, cb0[58].z, cb0[58].w
  55: mul r0.xyzw, r2.yyyy, cb0[77].xyzw
  56: mad r0.xyzw, cb0[76].xyzw, r2.xxxx, r0.xyzw
  57: mad r0.xyzw, cb0[78].xyzw, r2.zzzz, r0.xyzw
  58: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  59: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  60: add r1.x, -r2.x, l(1.000000)
  61: add r1.x, r1.x, -cb2[13].y
  62: add r1.z, -cb2[13].y, cb2[13].z
  63: div_sat r1.x, r1.x, r1.z
  64: mul r1.z, cb2[0].x, l(0.030000)
  65: mad r1.x, cb2[13].x, r1.x, r1.z
  66: add r1.z, -r0.w, -r1.x
  67: div r1.x, -r1.x, cb0[21].z
  68: add r0.z, r0.z, r1.x
  69: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  70: mul r1.x, r0.w, r1.x
  71: mov o3.xyw, r0.xyxw
  72: div r0.x, r1.x, -r1.z
  73: movc o3.z, r1.y, r0.x, r0.z
  74: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 76 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 104: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 105: mov o0.w, r0.w
 106: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 58 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r0.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r0.xyzx
  46: mov o1.w, l(0)
  47: mul r2.xyzw, r0.yyyy, cb0[77].xyzw
  48: mad r2.xyzw, cb0[76].xyzw, r0.xxxx, r2.xyzw
  49: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r2.xyzw
  50: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  51: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  52: add r1.x, -r2.x, l(1.000000)
  53: add r1.x, r1.x, -cb2[13].y
  54: add r1.z, -cb2[13].y, cb2[13].z
  55: div_sat r1.x, r1.x, r1.z
  56: mul r1.z, cb2[0].x, l(0.030000)
  57: mad r1.x, cb2[13].x, r1.x, r1.z
  58: add r1.z, -r0.w, -r1.x
  59: div r1.x, -r1.x, cb0[21].z
  60: add r0.z, r0.z, r1.x
  61: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  62: mul r1.x, r0.w, r1.x
  63: mov o3.xyw, r0.xyxw
  64: div r0.x, r1.x, -r1.z
  65: movc o3.z, r1.y, r0.x, r0.z
  66: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 125 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], immediateIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb3[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb3[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  48: min r4.w, cb2[11].z, l(4.000000)
  49: add r5.x, cb4[9].w, -cb4[10].x
  50: add r5.y, cb4[9].w, cb4[10].x
  51: add r5.y, -r5.x, r5.y
  52: add r4.z, r4.z, -r5.x
  53: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  54: mul_sat r4.z, r4.z, r5.y
  55: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  56: mul r4.z, r4.z, r4.z
  57: mul r4.z, r4.z, r5.z
  58: mul r4.z, r1.w, r4.z
  59: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  60: mad r6.x, r4.z, l(0.500000), l(0.500000)
  61: movc r4.z, r5.z, r6.x, r4.z
  62: ne r6.x, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  70: add r6.w, -cb0[6].y, cb2[1].y
  71: lt r6.w, r6.w, l(0.000000)
  72: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  73: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  74: mul r7.x, r6.w, r7.x
  75: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  76: mul r6.y, r6.w, r6.y
  77: lt r6.y, l(0.000000), r6.y
  78: movc r6.y, r6.y, r3.x, r2.x
  79: ge r6.z, cb4[10].z, l(1.000000)
  80: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  81: mad r6.w, r6.z, r7.x, l(0.500000)
  82: ge r7.x, r6.w, -r6.w
  83: movc r7.x, r7.x, l(1.000000), l(-1.000000)
  84: mul r6.w, r6.w, r7.x
  85: frc r6.w, r6.w
  86: mul r6.w, r6.w, r7.x
  87: ge r6.y, r6.y, r6.w
  88: and r6.y, r6.y, l(0x3f800000)
  89: movc r4.z, r5.w, r6.y, r4.z
  90: add r4.x, r4.x, l(-1.000000)
  91: mad r4.x, cb4[10].w, r4.x, l(1.000000)
  92: movc r4.x, r4.y, l(1.000000), r4.x
  93: mul r4.x, r4.x, r4.z
  94: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
  95: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
  96: mul r4.xyz, r4.wwww, r4.xyzx
  97: mov_sat r8.xyz, cb0[7].xyzx
  98: min r4.w, cb0[11].x, cb2[11].y
  99: ftoi r4.w, r4.w
 100: mov r10.xyz, l(0,0,0,0)
 101: mov r6.y, l(0)
 102: loop 
 103:   ige r6.w, r6.y, r4.w
 104:   breakc_nz r6.w
 105:   ushr r6.w, r6.y, l(2)
 106:   and r7.w, r6.y, l(3)
 107:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 108:   ftoi r6.w, r6.w
 109:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 110:   dp3 r7.w, r11.xyzx, r11.xyzx
 111:   max r7.w, r7.w, l(0.000061)
 112:   rsq r8.w, r7.w
 113:   mul r11.xzw, r8.wwww, r11.xxyz
 114:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 115:   mul r7.w, r7.w, cb1[r6.w + 512].x
 116:   mad r7.w, -r7.w, r7.w, l(1.000000)
 117:   max r7.w, r7.w, l(0.000000)
 118:   mul r7.w, r7.w, r7.w
 119:   mul r7.w, r7.w, r9.w
 120:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 121:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 122:   mul r9.w, r9.w, r9.w
 123:   mul r7.w, r7.w, r9.w
 124:   dp3 r9.w, r2.yzwy, r11.xzwx
 125:   min r7.w, r7.w, l(4.000000)
 126:   add r9.w, -r5.x, r9.w
 127:   mul_sat r9.w, r5.y, r9.w
 128:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 129:   mul r9.w, r9.w, r9.w
 130:   mul r9.w, r9.w, r10.w
 131:   mul r9.w, r1.w, r9.w
 132:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 133:   movc r9.w, r5.z, r10.w, r9.w
 134:   dp2 r12.x, r11.wxww, r9.xyxx
 135:   dp2 r12.y, r11.wxww, r9.yzyy
 136:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 137:   mad r8.w, -r11.y, r8.w, cb2[1].y
 138:   lt r8.w, r8.w, l(0.000000)
 139:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 140:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 141:   mul r10.w, r8.w, r10.w
 142:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 143:   mul r8.w, r8.w, r11.x
 144:   lt r8.w, l(0.000000), r8.w
 145:   movc r8.w, r8.w, r3.x, r2.x
 146:   mad r10.w, r6.z, r10.w, l(0.500000)
 147:   ge r11.x, r10.w, -r10.w
 148:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 149:   mul r10.w, r10.w, r11.x
 150:   frc r10.w, r10.w
 151:   mul r10.w, r10.w, r11.x
 152:   ge r8.w, r8.w, r10.w
 153:   and r8.w, r8.w, l(0x3f800000)
 154:   movc r8.w, r5.w, r8.w, r9.w
 155:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 156:   mul r11.xyz, r7.wwww, r11.xyzx
 157:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 158:   mul r11.xyz, r11.xyzx, r12.xyzx
 159:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 160:   iadd r6.y, r6.y, l(1)
 161: endloop 
 162: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 163: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 164: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 165: max r2.xyz, r2.xyzx, r3.yzwy
 166: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 167: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 168: mov o0.w, r0.w
 169: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 67 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r2.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r2.xyzx
  46: mul r0.x, r0.z, cb0[77].z
  47: mad r0.x, cb0[76].z, r0.y, r0.x
  48: mad r0.x, cb0[78].z, r0.w, r0.x
  49: add r0.x, r0.x, cb0[79].z
  50: div r0.x, r0.x, cb0[21].y
  51: add r0.x, -r0.x, l(1.000000)
  52: mul r0.x, r0.x, cb0[21].z
  53: max r0.x, r0.x, l(0.000000)
  54: mad_sat o1.w, r0.x, cb0[58].z, cb0[58].w
  55: mul r0.xyzw, r2.yyyy, cb0[77].xyzw
  56: mad r0.xyzw, cb0[76].xyzw, r2.xxxx, r0.xyzw
  57: mad r0.xyzw, cb0[78].xyzw, r2.zzzz, r0.xyzw
  58: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  59: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  60: add r1.x, -r2.x, l(1.000000)
  61: add r1.x, r1.x, -cb2[13].y
  62: add r1.z, -cb2[13].y, cb2[13].z
  63: div_sat r1.x, r1.x, r1.z
  64: mul r1.z, cb2[0].x, l(0.030000)
  65: mad r1.x, cb2[13].x, r1.x, r1.z
  66: add r1.z, -r0.w, -r1.x
  67: div r1.x, -r1.x, cb0[21].z
  68: add r0.z, r0.z, r1.x
  69: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  70: mul r1.x, r0.w, r1.x
  71: mov o3.xyw, r0.xyxw
  72: div r0.x, r1.x, -r1.z
  73: movc o3.z, r1.y, r0.x, r0.z
  74: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 126 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], immediateIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb3[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb3[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  48: min r4.w, cb2[11].z, l(4.000000)
  49: add r5.x, cb4[9].w, -cb4[10].x
  50: add r5.y, cb4[9].w, cb4[10].x
  51: add r5.y, -r5.x, r5.y
  52: add r4.z, r4.z, -r5.x
  53: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  54: mul_sat r4.z, r4.z, r5.y
  55: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  56: mul r4.z, r4.z, r4.z
  57: mul r4.z, r4.z, r5.z
  58: mul r4.z, r1.w, r4.z
  59: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  60: mad r6.x, r4.z, l(0.500000), l(0.500000)
  61: movc r4.z, r5.z, r6.x, r4.z
  62: ne r6.x, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  70: add r6.w, -cb0[6].y, cb2[1].y
  71: lt r6.w, r6.w, l(0.000000)
  72: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  73: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  74: mul r7.x, r6.w, r7.x
  75: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  76: mul r6.y, r6.w, r6.y
  77: lt r6.y, l(0.000000), r6.y
  78: movc r6.y, r6.y, r3.x, r2.x
  79: ge r6.z, cb4[10].z, l(1.000000)
  80: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  81: mad r6.w, r6.z, r7.x, l(0.500000)
  82: ge r7.x, r6.w, -r6.w
  83: movc r7.x, r7.x, l(1.000000), l(-1.000000)
  84: mul r6.w, r6.w, r7.x
  85: frc r6.w, r6.w
  86: mul r6.w, r6.w, r7.x
  87: ge r6.y, r6.y, r6.w
  88: and r6.y, r6.y, l(0x3f800000)
  89: movc r4.z, r5.w, r6.y, r4.z
  90: add r4.x, r4.x, l(-1.000000)
  91: mad r4.x, cb4[10].w, r4.x, l(1.000000)
  92: movc r4.x, r4.y, l(1.000000), r4.x
  93: mul r4.x, r4.x, r4.z
  94: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
  95: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
  96: mul r4.xyz, r4.wwww, r4.xyzx
  97: mov_sat r8.xyz, cb0[7].xyzx
  98: min r4.w, cb0[11].x, cb2[11].y
  99: ftoi r4.w, r4.w
 100: mov r10.xyz, l(0,0,0,0)
 101: mov r6.y, l(0)
 102: loop 
 103:   ige r6.w, r6.y, r4.w
 104:   breakc_nz r6.w
 105:   ushr r6.w, r6.y, l(2)
 106:   and r7.w, r6.y, l(3)
 107:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 108:   ftoi r6.w, r6.w
 109:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 110:   dp3 r7.w, r11.xyzx, r11.xyzx
 111:   max r7.w, r7.w, l(0.000061)
 112:   rsq r8.w, r7.w
 113:   mul r11.xzw, r8.wwww, r11.xxyz
 114:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 115:   mul r7.w, r7.w, cb1[r6.w + 512].x
 116:   mad r7.w, -r7.w, r7.w, l(1.000000)
 117:   max r7.w, r7.w, l(0.000000)
 118:   mul r7.w, r7.w, r7.w
 119:   mul r7.w, r7.w, r9.w
 120:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 121:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 122:   mul r9.w, r9.w, r9.w
 123:   mul r7.w, r7.w, r9.w
 124:   dp3 r9.w, r2.yzwy, r11.xzwx
 125:   min r7.w, r7.w, l(4.000000)
 126:   add r9.w, -r5.x, r9.w
 127:   mul_sat r9.w, r5.y, r9.w
 128:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 129:   mul r9.w, r9.w, r9.w
 130:   mul r9.w, r9.w, r10.w
 131:   mul r9.w, r1.w, r9.w
 132:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 133:   movc r9.w, r5.z, r10.w, r9.w
 134:   dp2 r12.x, r11.wxww, r9.xyxx
 135:   dp2 r12.y, r11.wxww, r9.yzyy
 136:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 137:   mad r8.w, -r11.y, r8.w, cb2[1].y
 138:   lt r8.w, r8.w, l(0.000000)
 139:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 140:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 141:   mul r10.w, r8.w, r10.w
 142:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 143:   mul r8.w, r8.w, r11.x
 144:   lt r8.w, l(0.000000), r8.w
 145:   movc r8.w, r8.w, r3.x, r2.x
 146:   mad r10.w, r6.z, r10.w, l(0.500000)
 147:   ge r11.x, r10.w, -r10.w
 148:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 149:   mul r10.w, r10.w, r11.x
 150:   frc r10.w, r10.w
 151:   mul r10.w, r10.w, r11.x
 152:   ge r8.w, r8.w, r10.w
 153:   and r8.w, r8.w, l(0x3f800000)
 154:   movc r8.w, r5.w, r8.w, r9.w
 155:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 156:   mul r11.xyz, r7.wwww, r11.xyzx
 157:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 158:   mul r11.xyz, r11.xyzx, r12.xyzx
 159:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 160:   iadd r6.y, r6.y, l(1)
 161: endloop 
 162: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 163: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 164: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 165: max r2.xyz, r2.xyzx, r3.yzwy
 166: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 167: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 168: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 169: mov o0.w, r0.w
 170: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 58 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r0.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r0.xyzx
  46: mov o1.w, l(0)
  47: mul r2.xyzw, r0.yyyy, cb0[77].xyzw
  48: mad r2.xyzw, cb0[76].xyzw, r0.xxxx, r2.xyzw
  49: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r2.xyzw
  50: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  51: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  52: add r1.x, -r2.x, l(1.000000)
  53: add r1.x, r1.x, -cb2[13].y
  54: add r1.z, -cb2[13].y, cb2[13].z
  55: div_sat r1.x, r1.x, r1.z
  56: mul r1.z, cb2[0].x, l(0.030000)
  57: mad r1.x, cb2[13].x, r1.x, r1.z
  58: add r1.z, -r0.w, -r1.x
  59: div r1.x, -r1.x, cb0[21].z
  60: add r0.z, r0.z, r1.x
  61: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  62: mul r1.x, r0.w, r1.x
  63: mov o3.xyw, r0.xyxw
  64: div r0.x, r1.x, -r1.z
  65: movc o3.z, r1.y, r0.x, r0.z
  66: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 90 math, 9 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 9
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb2[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb2[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  65: min r2.z, cb1[11].z, l(4.000000)
  66: add r2.w, cb3[9].w, -cb3[10].x
  67: add r4.z, cb3[9].w, cb3[10].x
  68: add r4.z, -r2.w, r4.z
  69: add r2.y, -r2.w, r2.y
  70: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  71: mul_sat r2.y, r2.w, r2.y
  72: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  73: mul r2.y, r2.y, r2.y
  74: mul r2.y, r2.y, r2.w
  75: mul r1.w, r1.w, r2.y
  76: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  77: mad r4.z, r1.w, l(0.500000), l(0.500000)
  78: movc r1.w, r2.y, r4.z, r1.w
  79: ne r2.y, cb3[10].y, l(0.000000)
  80: sincos r5.x, r6.x, cb3[10].y
  81: mov r7.x, -r5.x
  82: mov r7.y, r6.x
  83: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  84: mov r7.z, r5.x
  85: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  86: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  87: add r2.y, -cb0[6].y, cb1[1].y
  88: lt r2.y, r2.y, l(0.000000)
  89: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  90: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  91: mul r5.x, r2.y, r5.x
  92: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  93: mul r2.y, r2.y, r4.z
  94: lt r2.y, l(0.000000), r2.y
  95: movc r2.x, r2.y, r3.x, r2.x
  96: ge r2.y, cb3[10].z, l(1.000000)
  97: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  98: mad r2.y, r2.y, r5.x, l(0.500000)
  99: ge r3.x, r2.y, -r2.y
 100: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 101: mul r2.y, r2.y, r3.x
 102: frc r2.y, r2.y
 103: mul r2.y, r2.y, r3.x
 104: ge r2.x, r2.x, r2.y
 105: and r2.x, r2.x, l(0x3f800000)
 106: movc r1.w, r2.w, r2.x, r1.w
 107: add r2.x, r4.x, l(-1.000000)
 108: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 109: movc r2.x, r4.y, l(1.000000), r2.x
 110: mul r1.w, r1.w, r2.x
 111: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 112: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 113: mul r2.xyz, r2.zzzz, r2.xywx
 114: mov_sat r4.xyz, cb0[7].xyzx
 115: mul r2.xyz, r2.xyzx, r4.xyzx
 116: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 117: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 118: max r2.xyz, r2.xyzx, r3.yzwy
 119: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 120: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 121: mov o0.w, r0.w
 122: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 67 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r2.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r2.xyzx
  46: mul r0.x, r0.z, cb0[77].z
  47: mad r0.x, cb0[76].z, r0.y, r0.x
  48: mad r0.x, cb0[78].z, r0.w, r0.x
  49: add r0.x, r0.x, cb0[79].z
  50: div r0.x, r0.x, cb0[21].y
  51: add r0.x, -r0.x, l(1.000000)
  52: mul r0.x, r0.x, cb0[21].z
  53: max r0.x, r0.x, l(0.000000)
  54: mad_sat o1.w, r0.x, cb0[58].z, cb0[58].w
  55: mul r0.xyzw, r2.yyyy, cb0[77].xyzw
  56: mad r0.xyzw, cb0[76].xyzw, r2.xxxx, r0.xyzw
  57: mad r0.xyzw, cb0[78].xyzw, r2.zzzz, r0.xyzw
  58: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  59: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  60: add r1.x, -r2.x, l(1.000000)
  61: add r1.x, r1.x, -cb2[13].y
  62: add r1.z, -cb2[13].y, cb2[13].z
  63: div_sat r1.x, r1.x, r1.z
  64: mul r1.z, cb2[0].x, l(0.030000)
  65: mad r1.x, cb2[13].x, r1.x, r1.z
  66: add r1.z, -r0.w, -r1.x
  67: div r1.x, -r1.x, cb0[21].z
  68: add r0.z, r0.z, r1.x
  69: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  70: mul r1.x, r0.w, r1.x
  71: mov o3.xyw, r0.xyxw
  72: div r0.x, r1.x, -r1.z
  73: movc o3.z, r1.y, r0.x, r0.z
  74: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 91 math, 9 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 9
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb2[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb2[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  65: min r2.z, cb1[11].z, l(4.000000)
  66: add r2.w, cb3[9].w, -cb3[10].x
  67: add r4.z, cb3[9].w, cb3[10].x
  68: add r4.z, -r2.w, r4.z
  69: add r2.y, -r2.w, r2.y
  70: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  71: mul_sat r2.y, r2.w, r2.y
  72: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  73: mul r2.y, r2.y, r2.y
  74: mul r2.y, r2.y, r2.w
  75: mul r1.w, r1.w, r2.y
  76: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  77: mad r4.z, r1.w, l(0.500000), l(0.500000)
  78: movc r1.w, r2.y, r4.z, r1.w
  79: ne r2.y, cb3[10].y, l(0.000000)
  80: sincos r5.x, r6.x, cb3[10].y
  81: mov r7.x, -r5.x
  82: mov r7.y, r6.x
  83: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  84: mov r7.z, r5.x
  85: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  86: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  87: add r2.y, -cb0[6].y, cb1[1].y
  88: lt r2.y, r2.y, l(0.000000)
  89: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  90: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  91: mul r5.x, r2.y, r5.x
  92: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  93: mul r2.y, r2.y, r4.z
  94: lt r2.y, l(0.000000), r2.y
  95: movc r2.x, r2.y, r3.x, r2.x
  96: ge r2.y, cb3[10].z, l(1.000000)
  97: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  98: mad r2.y, r2.y, r5.x, l(0.500000)
  99: ge r3.x, r2.y, -r2.y
 100: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 101: mul r2.y, r2.y, r3.x
 102: frc r2.y, r2.y
 103: mul r2.y, r2.y, r3.x
 104: ge r2.x, r2.x, r2.y
 105: and r2.x, r2.x, l(0x3f800000)
 106: movc r1.w, r2.w, r2.x, r1.w
 107: add r2.x, r4.x, l(-1.000000)
 108: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 109: movc r2.x, r4.y, l(1.000000), r2.x
 110: mul r1.w, r1.w, r2.x
 111: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 112: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 113: mul r2.xyz, r2.zzzz, r2.xywx
 114: mov_sat r4.xyz, cb0[7].xyzx
 115: mul r2.xyz, r2.xyzx, r4.xyzx
 116: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 117: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 118: max r2.xyz, r2.xyzx, r3.yzwy
 119: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 120: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 121: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 122: mov o0.w, r0.w
 123: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 58 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r0.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r0.xyzx
  46: mov o1.w, l(0)
  47: mul r2.xyzw, r0.yyyy, cb0[77].xyzw
  48: mad r2.xyzw, cb0[76].xyzw, r0.xxxx, r2.xyzw
  49: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r2.xyzw
  50: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  51: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  52: add r1.x, -r2.x, l(1.000000)
  53: add r1.x, r1.x, -cb2[13].y
  54: add r1.z, -cb2[13].y, cb2[13].z
  55: div_sat r1.x, r1.x, r1.z
  56: mul r1.z, cb2[0].x, l(0.030000)
  57: mad r1.x, cb2[13].x, r1.x, r1.z
  58: add r1.z, -r0.w, -r1.x
  59: div r1.x, -r1.x, cb0[21].z
  60: add r0.z, r0.z, r1.x
  61: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  62: mul r1.x, r0.w, r1.x
  63: mov o3.xyw, r0.xyxw
  64: div r0.x, r1.x, -r1.z
  65: movc o3.z, r1.y, r0.x, r0.z
  66: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 140 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb3[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb3[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb3[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  65: min r4.w, cb2[11].z, l(4.000000)
  66: add r5.x, cb4[9].w, -cb4[10].x
  67: add r5.y, cb4[9].w, cb4[10].x
  68: add r5.y, -r5.x, r5.y
  69: add r4.z, r4.z, -r5.x
  70: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  71: mul_sat r4.z, r4.z, r5.y
  72: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  73: mul r4.z, r4.z, r4.z
  74: mul r4.z, r4.z, r5.z
  75: mul r4.z, r1.w, r4.z
  76: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  77: mad r6.x, r4.z, l(0.500000), l(0.500000)
  78: movc r4.z, r5.z, r6.x, r4.z
  79: ne r6.x, cb4[10].y, l(0.000000)
  80: sincos r7.x, r8.x, cb4[10].y
  81: mov r9.x, -r7.x
  82: mov r9.y, r8.x
  83: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  84: mov r9.z, r7.x
  85: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  86: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  87: add r6.w, -cb0[6].y, cb2[1].y
  88: lt r6.w, r6.w, l(0.000000)
  89: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  90: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  91: mul r7.x, r6.w, r7.x
  92: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  93: mul r6.y, r6.w, r6.y
  94: lt r6.y, l(0.000000), r6.y
  95: movc r6.y, r6.y, r3.x, r2.x
  96: ge r6.z, cb4[10].z, l(1.000000)
  97: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  98: mad r6.w, r6.z, r7.x, l(0.500000)
  99: ge r7.x, r6.w, -r6.w
 100: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 101: mul r6.w, r6.w, r7.x
 102: frc r6.w, r6.w
 103: mul r6.w, r6.w, r7.x
 104: ge r6.y, r6.y, r6.w
 105: and r6.y, r6.y, l(0x3f800000)
 106: movc r4.z, r5.w, r6.y, r4.z
 107: add r4.x, r4.x, l(-1.000000)
 108: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 109: movc r4.x, r4.y, l(1.000000), r4.x
 110: mul r4.x, r4.x, r4.z
 111: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 112: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 113: mul r4.xyz, r4.wwww, r4.xyzx
 114: mov_sat r8.xyz, cb0[7].xyzx
 115: min r4.w, cb0[11].x, cb2[11].y
 116: ftoi r4.w, r4.w
 117: mov r10.xyz, l(0,0,0,0)
 118: mov r6.y, l(0)
 119: loop 
 120:   ige r6.w, r6.y, r4.w
 121:   breakc_nz r6.w
 122:   ushr r6.w, r6.y, l(2)
 123:   and r7.w, r6.y, l(3)
 124:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 125:   ftoi r6.w, r6.w
 126:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 127:   dp3 r7.w, r11.xyzx, r11.xyzx
 128:   max r7.w, r7.w, l(0.000061)
 129:   rsq r8.w, r7.w
 130:   mul r11.xzw, r8.wwww, r11.xxyz
 131:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 132:   mul r7.w, r7.w, cb1[r6.w + 512].x
 133:   mad r7.w, -r7.w, r7.w, l(1.000000)
 134:   max r7.w, r7.w, l(0.000000)
 135:   mul r7.w, r7.w, r7.w
 136:   mul r7.w, r7.w, r9.w
 137:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 138:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 139:   mul r9.w, r9.w, r9.w
 140:   mul r7.w, r7.w, r9.w
 141:   dp3 r9.w, r2.yzwy, r11.xzwx
 142:   min r7.w, r7.w, l(4.000000)
 143:   add r9.w, -r5.x, r9.w
 144:   mul_sat r9.w, r5.y, r9.w
 145:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 146:   mul r9.w, r9.w, r9.w
 147:   mul r9.w, r9.w, r10.w
 148:   mul r9.w, r1.w, r9.w
 149:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 150:   movc r9.w, r5.z, r10.w, r9.w
 151:   dp2 r12.x, r11.wxww, r9.xyxx
 152:   dp2 r12.y, r11.wxww, r9.yzyy
 153:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 154:   mad r8.w, -r11.y, r8.w, cb2[1].y
 155:   lt r8.w, r8.w, l(0.000000)
 156:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 157:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 158:   mul r10.w, r8.w, r10.w
 159:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 160:   mul r8.w, r8.w, r11.x
 161:   lt r8.w, l(0.000000), r8.w
 162:   movc r8.w, r8.w, r3.x, r2.x
 163:   mad r10.w, r6.z, r10.w, l(0.500000)
 164:   ge r11.x, r10.w, -r10.w
 165:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 166:   mul r10.w, r10.w, r11.x
 167:   frc r10.w, r10.w
 168:   mul r10.w, r10.w, r11.x
 169:   ge r8.w, r8.w, r10.w
 170:   and r8.w, r8.w, l(0x3f800000)
 171:   movc r8.w, r5.w, r8.w, r9.w
 172:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 173:   mul r11.xyz, r7.wwww, r11.xyzx
 174:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 175:   mul r11.xyz, r11.xyzx, r12.xyzx
 176:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 177:   iadd r6.y, r6.y, l(1)
 178: endloop 
 179: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 180: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 181: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 182: max r2.xyz, r2.xyzx, r3.yzwy
 183: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 184: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 185: mov o0.w, r0.w
 186: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 67 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
  Vector4 unity_FogParams at 928
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r2.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r2.xyzx
  46: mul r0.x, r0.z, cb0[77].z
  47: mad r0.x, cb0[76].z, r0.y, r0.x
  48: mad r0.x, cb0[78].z, r0.w, r0.x
  49: add r0.x, r0.x, cb0[79].z
  50: div r0.x, r0.x, cb0[21].y
  51: add r0.x, -r0.x, l(1.000000)
  52: mul r0.x, r0.x, cb0[21].z
  53: max r0.x, r0.x, l(0.000000)
  54: mad_sat o1.w, r0.x, cb0[58].z, cb0[58].w
  55: mul r0.xyzw, r2.yyyy, cb0[77].xyzw
  56: mad r0.xyzw, cb0[76].xyzw, r2.xxxx, r0.xyzw
  57: mad r0.xyzw, cb0[78].xyzw, r2.zzzz, r0.xyzw
  58: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  59: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  60: add r1.x, -r2.x, l(1.000000)
  61: add r1.x, r1.x, -cb2[13].y
  62: add r1.z, -cb2[13].y, cb2[13].z
  63: div_sat r1.x, r1.x, r1.z
  64: mul r1.z, cb2[0].x, l(0.030000)
  65: mad r1.x, cb2[13].x, r1.x, r1.z
  66: add r1.z, -r0.w, -r1.x
  67: div r1.x, -r1.x, cb0[21].z
  68: add r0.z, r0.z, r1.x
  69: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  70: mul r1.x, r0.w, r1.x
  71: mov o3.xyw, r0.xyxw
  72: div r0.x, r1.x, -r1.z
  73: movc o3.z, r1.y, r0.x, r0.z
  74: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 141 math, 13 temp registers, 5 textures, 5 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[28], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 13
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb3[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb3[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb3[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r4.z, r2.yzwy, cb0[6].xyzx
  65: min r4.w, cb2[11].z, l(4.000000)
  66: add r5.x, cb4[9].w, -cb4[10].x
  67: add r5.y, cb4[9].w, cb4[10].x
  68: add r5.y, -r5.x, r5.y
  69: add r4.z, r4.z, -r5.x
  70: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
  71: mul_sat r4.z, r4.z, r5.y
  72: mad r5.z, r4.z, l(-2.000000), l(3.000000)
  73: mul r4.z, r4.z, r4.z
  74: mul r4.z, r4.z, r5.z
  75: mul r4.z, r1.w, r4.z
  76: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
  77: mad r6.x, r4.z, l(0.500000), l(0.500000)
  78: movc r4.z, r5.z, r6.x, r4.z
  79: ne r6.x, cb4[10].y, l(0.000000)
  80: sincos r7.x, r8.x, cb4[10].y
  81: mov r9.x, -r7.x
  82: mov r9.y, r8.x
  83: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  84: mov r9.z, r7.x
  85: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  86: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
  87: add r6.w, -cb0[6].y, cb2[1].y
  88: lt r6.w, r6.w, l(0.000000)
  89: movc r6.w, r6.w, l(1.000000), l(-1.000000)
  90: dp2 r7.x, cb2[2].xzxx, r6.yzyy
  91: mul r7.x, r6.w, r7.x
  92: dp2 r6.y, cb2[0].xzxx, r6.yzyy
  93: mul r6.y, r6.w, r6.y
  94: lt r6.y, l(0.000000), r6.y
  95: movc r6.y, r6.y, r3.x, r2.x
  96: ge r6.z, cb4[10].z, l(1.000000)
  97: movc r6.z, r6.z, l(0.500000), l(-0.500000)
  98: mad r6.w, r6.z, r7.x, l(0.500000)
  99: ge r7.x, r6.w, -r6.w
 100: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 101: mul r6.w, r6.w, r7.x
 102: frc r6.w, r6.w
 103: mul r6.w, r6.w, r7.x
 104: ge r6.y, r6.y, r6.w
 105: and r6.y, r6.y, l(0x3f800000)
 106: movc r4.z, r5.w, r6.y, r4.z
 107: add r4.x, r4.x, l(-1.000000)
 108: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 109: movc r4.x, r4.y, l(1.000000), r4.x
 110: mul r4.x, r4.x, r4.z
 111: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 112: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 113: mul r4.xyz, r4.wwww, r4.xyzx
 114: mov_sat r8.xyz, cb0[7].xyzx
 115: min r4.w, cb0[11].x, cb2[11].y
 116: ftoi r4.w, r4.w
 117: mov r10.xyz, l(0,0,0,0)
 118: mov r6.y, l(0)
 119: loop 
 120:   ige r6.w, r6.y, r4.w
 121:   breakc_nz r6.w
 122:   ushr r6.w, r6.y, l(2)
 123:   and r7.w, r6.y, l(3)
 124:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 125:   ftoi r6.w, r6.w
 126:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 127:   dp3 r7.w, r11.xyzx, r11.xyzx
 128:   max r7.w, r7.w, l(0.000061)
 129:   rsq r8.w, r7.w
 130:   mul r11.xzw, r8.wwww, r11.xxyz
 131:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 132:   mul r7.w, r7.w, cb1[r6.w + 512].x
 133:   mad r7.w, -r7.w, r7.w, l(1.000000)
 134:   max r7.w, r7.w, l(0.000000)
 135:   mul r7.w, r7.w, r7.w
 136:   mul r7.w, r7.w, r9.w
 137:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 138:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 139:   mul r9.w, r9.w, r9.w
 140:   mul r7.w, r7.w, r9.w
 141:   dp3 r9.w, r2.yzwy, r11.xzwx
 142:   min r7.w, r7.w, l(4.000000)
 143:   add r9.w, -r5.x, r9.w
 144:   mul_sat r9.w, r5.y, r9.w
 145:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 146:   mul r9.w, r9.w, r9.w
 147:   mul r9.w, r9.w, r10.w
 148:   mul r9.w, r1.w, r9.w
 149:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 150:   movc r9.w, r5.z, r10.w, r9.w
 151:   dp2 r12.x, r11.wxww, r9.xyxx
 152:   dp2 r12.y, r11.wxww, r9.yzyy
 153:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 154:   mad r8.w, -r11.y, r8.w, cb2[1].y
 155:   lt r8.w, r8.w, l(0.000000)
 156:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 157:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 158:   mul r10.w, r8.w, r10.w
 159:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 160:   mul r8.w, r8.w, r11.x
 161:   lt r8.w, l(0.000000), r8.w
 162:   movc r8.w, r8.w, r3.x, r2.x
 163:   mad r10.w, r6.z, r10.w, l(0.500000)
 164:   ge r11.x, r10.w, -r10.w
 165:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 166:   mul r10.w, r10.w, r11.x
 167:   frc r10.w, r10.w
 168:   mul r10.w, r10.w, r11.x
 169:   ge r8.w, r8.w, r10.w
 170:   and r8.w, r8.w, l(0x3f800000)
 171:   movc r8.w, r5.w, r8.w, r9.w
 172:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 173:   mul r11.xyz, r7.wwww, r11.xyzx
 174:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 175:   mul r11.xyz, r11.xyzx, r12.xyzx
 176:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 177:   iadd r6.y, r6.y, l(1)
 178: endloop 
 179: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 180: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 181: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 182: max r2.xyz, r2.xyzx, r3.yzwy
 183: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 184: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 185: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 186: mov o0.w, r0.w
 187: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 185 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 276: mov o0.w, r0.w
 277: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 186 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 276: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 277: mov o0.w, r0.w
 278: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 235 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], immediateIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb3[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb3[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb3[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 220: min r4.w, cb2[11].z, l(4.000000)
 221: add r5.x, cb4[9].w, -cb4[10].x
 222: add r5.y, cb4[9].w, cb4[10].x
 223: add r5.y, -r5.x, r5.y
 224: add r4.z, r4.z, -r5.x
 225: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 226: mul_sat r4.z, r4.z, r5.y
 227: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 228: mul r4.z, r4.z, r4.z
 229: mul r4.z, r4.z, r5.z
 230: mul r4.z, r1.w, r4.z
 231: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 232: mad r6.x, r4.z, l(0.500000), l(0.500000)
 233: movc r4.z, r5.z, r6.x, r4.z
 234: ne r6.x, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 242: add r6.w, -cb0[6].y, cb2[1].y
 243: lt r6.w, r6.w, l(0.000000)
 244: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 245: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 246: mul r7.x, r6.w, r7.x
 247: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 248: mul r6.y, r6.w, r6.y
 249: lt r6.y, l(0.000000), r6.y
 250: movc r6.y, r6.y, r3.x, r2.x
 251: ge r6.z, cb4[10].z, l(1.000000)
 252: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 253: mad r6.w, r6.z, r7.x, l(0.500000)
 254: ge r7.x, r6.w, -r6.w
 255: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 256: mul r6.w, r6.w, r7.x
 257: frc r6.w, r6.w
 258: mul r6.w, r6.w, r7.x
 259: ge r6.y, r6.y, r6.w
 260: and r6.y, r6.y, l(0x3f800000)
 261: movc r4.z, r5.w, r6.y, r4.z
 262: add r4.x, r4.x, l(-1.000000)
 263: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 264: movc r4.x, r4.y, l(1.000000), r4.x
 265: mul r4.x, r4.x, r4.z
 266: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 267: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 268: mul r4.xyz, r4.wwww, r4.xyzx
 269: mov_sat r8.xyz, cb0[7].xyzx
 270: min r4.w, cb0[11].x, cb2[11].y
 271: ftoi r4.w, r4.w
 272: mov r10.xyz, l(0,0,0,0)
 273: mov r6.y, l(0)
 274: loop 
 275:   ige r6.w, r6.y, r4.w
 276:   breakc_nz r6.w
 277:   ushr r6.w, r6.y, l(2)
 278:   and r7.w, r6.y, l(3)
 279:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 280:   ftoi r6.w, r6.w
 281:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 282:   dp3 r7.w, r11.xyzx, r11.xyzx
 283:   max r7.w, r7.w, l(0.000061)
 284:   rsq r8.w, r7.w
 285:   mul r11.xzw, r8.wwww, r11.xxyz
 286:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 287:   mul r7.w, r7.w, cb1[r6.w + 512].x
 288:   mad r7.w, -r7.w, r7.w, l(1.000000)
 289:   max r7.w, r7.w, l(0.000000)
 290:   mul r7.w, r7.w, r7.w
 291:   mul r7.w, r7.w, r9.w
 292:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 293:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 294:   mul r9.w, r9.w, r9.w
 295:   mul r7.w, r7.w, r9.w
 296:   dp3 r9.w, r2.yzwy, r11.xzwx
 297:   min r7.w, r7.w, l(4.000000)
 298:   add r9.w, -r5.x, r9.w
 299:   mul_sat r9.w, r5.y, r9.w
 300:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 301:   mul r9.w, r9.w, r9.w
 302:   mul r9.w, r9.w, r10.w
 303:   mul r9.w, r1.w, r9.w
 304:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 305:   movc r9.w, r5.z, r10.w, r9.w
 306:   dp2 r12.x, r11.wxww, r9.xyxx
 307:   dp2 r12.y, r11.wxww, r9.yzyy
 308:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 309:   mad r8.w, -r11.y, r8.w, cb2[1].y
 310:   lt r8.w, r8.w, l(0.000000)
 311:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 312:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 313:   mul r10.w, r8.w, r10.w
 314:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 315:   mul r8.w, r8.w, r11.x
 316:   lt r8.w, l(0.000000), r8.w
 317:   movc r8.w, r8.w, r3.x, r2.x
 318:   mad r10.w, r6.z, r10.w, l(0.500000)
 319:   ge r11.x, r10.w, -r10.w
 320:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 321:   mul r10.w, r10.w, r11.x
 322:   frc r10.w, r10.w
 323:   mul r10.w, r10.w, r11.x
 324:   ge r8.w, r8.w, r10.w
 325:   and r8.w, r8.w, l(0x3f800000)
 326:   movc r8.w, r5.w, r8.w, r9.w
 327:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 328:   mul r11.xyz, r7.wwww, r11.xyzx
 329:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 330:   mul r11.xyz, r11.xyzx, r12.xyzx
 331:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 332:   iadd r6.y, r6.y, l(1)
 333: endloop 
 334: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 335: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 336: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 337: max r2.xyz, r2.xyzx, r3.yzwy
 338: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 339: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 340: mov o0.w, r0.w
 341: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 236 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], immediateIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r4.xyw, cb3[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb3[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb3[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb3[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb3[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 220: min r4.w, cb2[11].z, l(4.000000)
 221: add r5.x, cb4[9].w, -cb4[10].x
 222: add r5.y, cb4[9].w, cb4[10].x
 223: add r5.y, -r5.x, r5.y
 224: add r4.z, r4.z, -r5.x
 225: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 226: mul_sat r4.z, r4.z, r5.y
 227: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 228: mul r4.z, r4.z, r4.z
 229: mul r4.z, r4.z, r5.z
 230: mul r4.z, r1.w, r4.z
 231: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 232: mad r6.x, r4.z, l(0.500000), l(0.500000)
 233: movc r4.z, r5.z, r6.x, r4.z
 234: ne r6.x, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 242: add r6.w, -cb0[6].y, cb2[1].y
 243: lt r6.w, r6.w, l(0.000000)
 244: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 245: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 246: mul r7.x, r6.w, r7.x
 247: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 248: mul r6.y, r6.w, r6.y
 249: lt r6.y, l(0.000000), r6.y
 250: movc r6.y, r6.y, r3.x, r2.x
 251: ge r6.z, cb4[10].z, l(1.000000)
 252: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 253: mad r6.w, r6.z, r7.x, l(0.500000)
 254: ge r7.x, r6.w, -r6.w
 255: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 256: mul r6.w, r6.w, r7.x
 257: frc r6.w, r6.w
 258: mul r6.w, r6.w, r7.x
 259: ge r6.y, r6.y, r6.w
 260: and r6.y, r6.y, l(0x3f800000)
 261: movc r4.z, r5.w, r6.y, r4.z
 262: add r4.x, r4.x, l(-1.000000)
 263: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 264: movc r4.x, r4.y, l(1.000000), r4.x
 265: mul r4.x, r4.x, r4.z
 266: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 267: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 268: mul r4.xyz, r4.wwww, r4.xyzx
 269: mov_sat r8.xyz, cb0[7].xyzx
 270: min r4.w, cb0[11].x, cb2[11].y
 271: ftoi r4.w, r4.w
 272: mov r10.xyz, l(0,0,0,0)
 273: mov r6.y, l(0)
 274: loop 
 275:   ige r6.w, r6.y, r4.w
 276:   breakc_nz r6.w
 277:   ushr r6.w, r6.y, l(2)
 278:   and r7.w, r6.y, l(3)
 279:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 280:   ftoi r6.w, r6.w
 281:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 282:   dp3 r7.w, r11.xyzx, r11.xyzx
 283:   max r7.w, r7.w, l(0.000061)
 284:   rsq r8.w, r7.w
 285:   mul r11.xzw, r8.wwww, r11.xxyz
 286:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 287:   mul r7.w, r7.w, cb1[r6.w + 512].x
 288:   mad r7.w, -r7.w, r7.w, l(1.000000)
 289:   max r7.w, r7.w, l(0.000000)
 290:   mul r7.w, r7.w, r7.w
 291:   mul r7.w, r7.w, r9.w
 292:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 293:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 294:   mul r9.w, r9.w, r9.w
 295:   mul r7.w, r7.w, r9.w
 296:   dp3 r9.w, r2.yzwy, r11.xzwx
 297:   min r7.w, r7.w, l(4.000000)
 298:   add r9.w, -r5.x, r9.w
 299:   mul_sat r9.w, r5.y, r9.w
 300:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 301:   mul r9.w, r9.w, r9.w
 302:   mul r9.w, r9.w, r10.w
 303:   mul r9.w, r1.w, r9.w
 304:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 305:   movc r9.w, r5.z, r10.w, r9.w
 306:   dp2 r12.x, r11.wxww, r9.xyxx
 307:   dp2 r12.y, r11.wxww, r9.yzyy
 308:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 309:   mad r8.w, -r11.y, r8.w, cb2[1].y
 310:   lt r8.w, r8.w, l(0.000000)
 311:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 312:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 313:   mul r10.w, r8.w, r10.w
 314:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 315:   mul r8.w, r8.w, r11.x
 316:   lt r8.w, l(0.000000), r8.w
 317:   movc r8.w, r8.w, r3.x, r2.x
 318:   mad r10.w, r6.z, r10.w, l(0.500000)
 319:   ge r11.x, r10.w, -r10.w
 320:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 321:   mul r10.w, r10.w, r11.x
 322:   frc r10.w, r10.w
 323:   mul r10.w, r10.w, r11.x
 324:   ge r8.w, r8.w, r10.w
 325:   and r8.w, r8.w, l(0x3f800000)
 326:   movc r8.w, r5.w, r8.w, r9.w
 327:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 328:   mul r11.xyz, r7.wwww, r11.xyzx
 329:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 330:   mul r11.xyz, r11.xyzx, r12.xyzx
 331:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 332:   iadd r6.y, r6.y, l(1)
 333: endloop 
 334: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 335: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 336: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 337: max r2.xyz, r2.xyzx, r3.yzwy
 338: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 339: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 340: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 341: mov o0.w, r0.w
 342: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 200 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb2[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb2[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb2[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb2[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb2[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 237: min r2.z, cb1[11].z, l(4.000000)
 238: add r2.w, cb3[9].w, -cb3[10].x
 239: add r4.z, cb3[9].w, cb3[10].x
 240: add r4.z, -r2.w, r4.z
 241: add r2.y, -r2.w, r2.y
 242: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 243: mul_sat r2.y, r2.w, r2.y
 244: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 245: mul r2.y, r2.y, r2.y
 246: mul r2.y, r2.y, r2.w
 247: mul r1.w, r1.w, r2.y
 248: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 249: mad r4.z, r1.w, l(0.500000), l(0.500000)
 250: movc r1.w, r2.y, r4.z, r1.w
 251: ne r2.y, cb3[10].y, l(0.000000)
 252: sincos r5.x, r6.x, cb3[10].y
 253: mov r7.x, -r5.x
 254: mov r7.y, r6.x
 255: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 256: mov r7.z, r5.x
 257: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 258: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 259: add r2.y, -cb0[6].y, cb1[1].y
 260: lt r2.y, r2.y, l(0.000000)
 261: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 262: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 263: mul r5.x, r2.y, r5.x
 264: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 265: mul r2.y, r2.y, r4.z
 266: lt r2.y, l(0.000000), r2.y
 267: movc r2.x, r2.y, r3.x, r2.x
 268: ge r2.y, cb3[10].z, l(1.000000)
 269: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 270: mad r2.y, r2.y, r5.x, l(0.500000)
 271: ge r3.x, r2.y, -r2.y
 272: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 273: mul r2.y, r2.y, r3.x
 274: frc r2.y, r2.y
 275: mul r2.y, r2.y, r3.x
 276: ge r2.x, r2.x, r2.y
 277: and r2.x, r2.x, l(0x3f800000)
 278: movc r1.w, r2.w, r2.x, r1.w
 279: add r2.x, r4.x, l(-1.000000)
 280: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 281: movc r2.x, r4.y, l(1.000000), r2.x
 282: mul r1.w, r1.w, r2.x
 283: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 284: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 285: mul r2.xyz, r2.zzzz, r2.xywx
 286: mov_sat r4.xyz, cb0[7].xyzx
 287: mul r2.xyz, r2.xyzx, r4.xyzx
 288: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 289: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 290: max r2.xyz, r2.xyzx, r3.yzwy
 291: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 292: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 293: mov o0.w, r0.w
 294: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 201 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb2[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb2[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb2[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb2[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb2[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 237: min r2.z, cb1[11].z, l(4.000000)
 238: add r2.w, cb3[9].w, -cb3[10].x
 239: add r4.z, cb3[9].w, cb3[10].x
 240: add r4.z, -r2.w, r4.z
 241: add r2.y, -r2.w, r2.y
 242: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 243: mul_sat r2.y, r2.w, r2.y
 244: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 245: mul r2.y, r2.y, r2.y
 246: mul r2.y, r2.y, r2.w
 247: mul r1.w, r1.w, r2.y
 248: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 249: mad r4.z, r1.w, l(0.500000), l(0.500000)
 250: movc r1.w, r2.y, r4.z, r1.w
 251: ne r2.y, cb3[10].y, l(0.000000)
 252: sincos r5.x, r6.x, cb3[10].y
 253: mov r7.x, -r5.x
 254: mov r7.y, r6.x
 255: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 256: mov r7.z, r5.x
 257: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 258: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 259: add r2.y, -cb0[6].y, cb1[1].y
 260: lt r2.y, r2.y, l(0.000000)
 261: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 262: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 263: mul r5.x, r2.y, r5.x
 264: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 265: mul r2.y, r2.y, r4.z
 266: lt r2.y, l(0.000000), r2.y
 267: movc r2.x, r2.y, r3.x, r2.x
 268: ge r2.y, cb3[10].z, l(1.000000)
 269: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 270: mad r2.y, r2.y, r5.x, l(0.500000)
 271: ge r3.x, r2.y, -r2.y
 272: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 273: mul r2.y, r2.y, r3.x
 274: frc r2.y, r2.y
 275: mul r2.y, r2.y, r3.x
 276: ge r2.x, r2.x, r2.y
 277: and r2.x, r2.x, l(0x3f800000)
 278: movc r1.w, r2.w, r2.x, r1.w
 279: add r2.x, r4.x, l(-1.000000)
 280: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 281: movc r2.x, r4.y, l(1.000000), r2.x
 282: mul r1.w, r1.w, r2.x
 283: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 284: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 285: mul r2.xyz, r2.zzzz, r2.xywx
 286: mov_sat r4.xyz, cb0[7].xyzx
 287: mul r2.xyz, r2.xyzx, r4.xyzx
 288: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 289: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 290: max r2.xyz, r2.xyzx, r3.yzwy
 291: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 292: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 293: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 294: mov o0.w, r0.w
 295: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 250 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb3[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb3[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb3[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb3[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb3[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb3[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 237: min r4.w, cb2[11].z, l(4.000000)
 238: add r5.x, cb4[9].w, -cb4[10].x
 239: add r5.y, cb4[9].w, cb4[10].x
 240: add r5.y, -r5.x, r5.y
 241: add r4.z, r4.z, -r5.x
 242: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 243: mul_sat r4.z, r4.z, r5.y
 244: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 245: mul r4.z, r4.z, r4.z
 246: mul r4.z, r4.z, r5.z
 247: mul r4.z, r1.w, r4.z
 248: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 249: mad r6.x, r4.z, l(0.500000), l(0.500000)
 250: movc r4.z, r5.z, r6.x, r4.z
 251: ne r6.x, cb4[10].y, l(0.000000)
 252: sincos r7.x, r8.x, cb4[10].y
 253: mov r9.x, -r7.x
 254: mov r9.y, r8.x
 255: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 256: mov r9.z, r7.x
 257: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 258: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 259: add r6.w, -cb0[6].y, cb2[1].y
 260: lt r6.w, r6.w, l(0.000000)
 261: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 262: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 263: mul r7.x, r6.w, r7.x
 264: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 265: mul r6.y, r6.w, r6.y
 266: lt r6.y, l(0.000000), r6.y
 267: movc r6.y, r6.y, r3.x, r2.x
 268: ge r6.z, cb4[10].z, l(1.000000)
 269: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 270: mad r6.w, r6.z, r7.x, l(0.500000)
 271: ge r7.x, r6.w, -r6.w
 272: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 273: mul r6.w, r6.w, r7.x
 274: frc r6.w, r6.w
 275: mul r6.w, r6.w, r7.x
 276: ge r6.y, r6.y, r6.w
 277: and r6.y, r6.y, l(0x3f800000)
 278: movc r4.z, r5.w, r6.y, r4.z
 279: add r4.x, r4.x, l(-1.000000)
 280: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 281: movc r4.x, r4.y, l(1.000000), r4.x
 282: mul r4.x, r4.x, r4.z
 283: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 284: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 285: mul r4.xyz, r4.wwww, r4.xyzx
 286: mov_sat r8.xyz, cb0[7].xyzx
 287: min r4.w, cb0[11].x, cb2[11].y
 288: ftoi r4.w, r4.w
 289: mov r10.xyz, l(0,0,0,0)
 290: mov r6.y, l(0)
 291: loop 
 292:   ige r6.w, r6.y, r4.w
 293:   breakc_nz r6.w
 294:   ushr r6.w, r6.y, l(2)
 295:   and r7.w, r6.y, l(3)
 296:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 297:   ftoi r6.w, r6.w
 298:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 299:   dp3 r7.w, r11.xyzx, r11.xyzx
 300:   max r7.w, r7.w, l(0.000061)
 301:   rsq r8.w, r7.w
 302:   mul r11.xzw, r8.wwww, r11.xxyz
 303:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 304:   mul r7.w, r7.w, cb1[r6.w + 512].x
 305:   mad r7.w, -r7.w, r7.w, l(1.000000)
 306:   max r7.w, r7.w, l(0.000000)
 307:   mul r7.w, r7.w, r7.w
 308:   mul r7.w, r7.w, r9.w
 309:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 310:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 311:   mul r9.w, r9.w, r9.w
 312:   mul r7.w, r7.w, r9.w
 313:   dp3 r9.w, r2.yzwy, r11.xzwx
 314:   min r7.w, r7.w, l(4.000000)
 315:   add r9.w, -r5.x, r9.w
 316:   mul_sat r9.w, r5.y, r9.w
 317:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 318:   mul r9.w, r9.w, r9.w
 319:   mul r9.w, r9.w, r10.w
 320:   mul r9.w, r1.w, r9.w
 321:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 322:   movc r9.w, r5.z, r10.w, r9.w
 323:   dp2 r12.x, r11.wxww, r9.xyxx
 324:   dp2 r12.y, r11.wxww, r9.yzyy
 325:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 326:   mad r8.w, -r11.y, r8.w, cb2[1].y
 327:   lt r8.w, r8.w, l(0.000000)
 328:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 329:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 330:   mul r10.w, r8.w, r10.w
 331:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 332:   mul r8.w, r8.w, r11.x
 333:   lt r8.w, l(0.000000), r8.w
 334:   movc r8.w, r8.w, r3.x, r2.x
 335:   mad r10.w, r6.z, r10.w, l(0.500000)
 336:   ge r11.x, r10.w, -r10.w
 337:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 338:   mul r10.w, r10.w, r11.x
 339:   frc r10.w, r10.w
 340:   mul r10.w, r10.w, r11.x
 341:   ge r8.w, r8.w, r10.w
 342:   and r8.w, r8.w, l(0x3f800000)
 343:   movc r8.w, r5.w, r8.w, r9.w
 344:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 345:   mul r11.xyz, r7.wwww, r11.xyzx
 346:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 347:   mul r11.xyz, r11.xyzx, r12.xyzx
 348:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 349:   iadd r6.y, r6.y, l(1)
 350: endloop 
 351: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 352: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 353: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 354: max r2.xyz, r2.xyzx, r3.yzwy
 355: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 356: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 357: mov o0.w, r0.w
 358: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 251 math, 19 temp registers, 5 textures, 11 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (528 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[29], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb3[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb3[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb3[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb3[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb3[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb3[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb3[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb3[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb3[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb3[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb3[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb3[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb3[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb3[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb3[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb3[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb3[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb3[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb3[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb3[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb3[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb3[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb3[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb3[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb3[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r4.z, r2.yzwy, cb0[6].xyzx
 237: min r4.w, cb2[11].z, l(4.000000)
 238: add r5.x, cb4[9].w, -cb4[10].x
 239: add r5.y, cb4[9].w, cb4[10].x
 240: add r5.y, -r5.x, r5.y
 241: add r4.z, r4.z, -r5.x
 242: div r5.y, l(1.000000, 1.000000, 1.000000, 1.000000), r5.y
 243: mul_sat r4.z, r4.z, r5.y
 244: mad r5.z, r4.z, l(-2.000000), l(3.000000)
 245: mul r4.z, r4.z, r4.z
 246: mul r4.z, r4.z, r5.z
 247: mul r4.z, r1.w, r4.z
 248: ne r5.zw, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxxy
 249: mad r6.x, r4.z, l(0.500000), l(0.500000)
 250: movc r4.z, r5.z, r6.x, r4.z
 251: ne r6.x, cb4[10].y, l(0.000000)
 252: sincos r7.x, r8.x, cb4[10].y
 253: mov r9.x, -r7.x
 254: mov r9.y, r8.x
 255: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 256: mov r9.z, r7.x
 257: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 258: movc r6.yz, r6.xxxx, r8.xxyx, cb0[6].xxzx
 259: add r6.w, -cb0[6].y, cb2[1].y
 260: lt r6.w, r6.w, l(0.000000)
 261: movc r6.w, r6.w, l(1.000000), l(-1.000000)
 262: dp2 r7.x, cb2[2].xzxx, r6.yzyy
 263: mul r7.x, r6.w, r7.x
 264: dp2 r6.y, cb2[0].xzxx, r6.yzyy
 265: mul r6.y, r6.w, r6.y
 266: lt r6.y, l(0.000000), r6.y
 267: movc r6.y, r6.y, r3.x, r2.x
 268: ge r6.z, cb4[10].z, l(1.000000)
 269: movc r6.z, r6.z, l(0.500000), l(-0.500000)
 270: mad r6.w, r6.z, r7.x, l(0.500000)
 271: ge r7.x, r6.w, -r6.w
 272: movc r7.x, r7.x, l(1.000000), l(-1.000000)
 273: mul r6.w, r6.w, r7.x
 274: frc r6.w, r6.w
 275: mul r6.w, r6.w, r7.x
 276: ge r6.y, r6.y, r6.w
 277: and r6.y, r6.y, l(0x3f800000)
 278: movc r4.z, r5.w, r6.y, r4.z
 279: add r4.x, r4.x, l(-1.000000)
 280: mad r4.x, cb4[10].w, r4.x, l(1.000000)
 281: movc r4.x, r4.y, l(1.000000), r4.x
 282: mul r4.x, r4.x, r4.z
 283: add r7.xyz, -cb4[11].yzwy, l(1.000000, 1.000000, 1.000000, 0.000000)
 284: mad r4.xyz, r4.xxxx, r7.xyzx, cb4[11].yzwy
 285: mul r4.xyz, r4.wwww, r4.xyzx
 286: mov_sat r8.xyz, cb0[7].xyzx
 287: min r4.w, cb0[11].x, cb2[11].y
 288: ftoi r4.w, r4.w
 289: mov r10.xyz, l(0,0,0,0)
 290: mov r6.y, l(0)
 291: loop 
 292:   ige r6.w, r6.y, r4.w
 293:   breakc_nz r6.w
 294:   ushr r6.w, r6.y, l(2)
 295:   and r7.w, r6.y, l(3)
 296:   dp4 r6.w, cb2[r6.w + 12].xyzw, icb[r7.w + 0].xyzw
 297:   ftoi r6.w, r6.w
 298:   mad r11.xyz, -v1.xyzx, cb1[r6.w + 0].wwww, cb1[r6.w + 0].xyzx
 299:   dp3 r7.w, r11.xyzx, r11.xyzx
 300:   max r7.w, r7.w, l(0.000061)
 301:   rsq r8.w, r7.w
 302:   mul r11.xzw, r8.wwww, r11.xxyz
 303:   div r9.w, l(1.000000, 1.000000, 1.000000, 1.000000), r7.w
 304:   mul r7.w, r7.w, cb1[r6.w + 512].x
 305:   mad r7.w, -r7.w, r7.w, l(1.000000)
 306:   max r7.w, r7.w, l(0.000000)
 307:   mul r7.w, r7.w, r7.w
 308:   mul r7.w, r7.w, r9.w
 309:   dp3 r9.w, cb1[r6.w + 768].xyzx, r11.xzwx
 310:   mad_sat r9.w, r9.w, cb1[r6.w + 512].z, cb1[r6.w + 512].w
 311:   mul r9.w, r9.w, r9.w
 312:   mul r7.w, r7.w, r9.w
 313:   dp3 r9.w, r2.yzwy, r11.xzwx
 314:   min r7.w, r7.w, l(4.000000)
 315:   add r9.w, -r5.x, r9.w
 316:   mul_sat r9.w, r5.y, r9.w
 317:   mad r10.w, r9.w, l(-2.000000), l(3.000000)
 318:   mul r9.w, r9.w, r9.w
 319:   mul r9.w, r9.w, r10.w
 320:   mul r9.w, r1.w, r9.w
 321:   mad r10.w, r9.w, l(0.500000), l(0.500000)
 322:   movc r9.w, r5.z, r10.w, r9.w
 323:   dp2 r12.x, r11.wxww, r9.xyxx
 324:   dp2 r12.y, r11.wxww, r9.yzyy
 325:   movc r11.xz, r6.xxxx, r12.xxyx, r11.xxwx
 326:   mad r8.w, -r11.y, r8.w, cb2[1].y
 327:   lt r8.w, r8.w, l(0.000000)
 328:   movc r8.w, r8.w, l(1.000000), l(-1.000000)
 329:   dp2 r10.w, cb2[2].xzxx, r11.xzxx
 330:   mul r10.w, r8.w, r10.w
 331:   dp2 r11.x, cb2[0].xzxx, r11.xzxx
 332:   mul r8.w, r8.w, r11.x
 333:   lt r8.w, l(0.000000), r8.w
 334:   movc r8.w, r8.w, r3.x, r2.x
 335:   mad r10.w, r6.z, r10.w, l(0.500000)
 336:   ge r11.x, r10.w, -r10.w
 337:   movc r11.x, r11.x, l(1.000000), l(-1.000000)
 338:   mul r10.w, r10.w, r11.x
 339:   frc r10.w, r10.w
 340:   mul r10.w, r10.w, r11.x
 341:   ge r8.w, r8.w, r10.w
 342:   and r8.w, r8.w, l(0x3f800000)
 343:   movc r8.w, r5.w, r8.w, r9.w
 344:   mad r11.xyz, r8.wwww, r7.xyzx, cb4[11].yzwy
 345:   mul r11.xyz, r7.wwww, r11.xyzx
 346:   mov_sat r12.xyz, cb1[r6.w + 256].xyzx
 347:   mul r11.xyz, r11.xyzx, r12.xyzx
 348:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 349:   iadd r6.y, r6.y, l(1)
 350: endloop 
 351: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 352: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 353: mad r2.xyz, r8.xyzx, r4.xyzx, r10.xyzx
 354: max r2.xyz, r2.xyzx, r3.yzwy
 355: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 356: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 357: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 358: mov o0.w, r0.w
 359: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 75 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 104: mov o0.w, r0.w
 105: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 76 math, 8 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 8
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  42: add r4.y, -cb2[27].x, l(1.000000)
  43: mad r4.x, r4.x, cb2[27].x, r4.y
  44: ge r4.y, l(0.000000), r4.z
  45: ge r4.z, r4.z, l(1.000000)
  46: or r4.y, r4.z, r4.y
  47: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  48: min r2.z, cb1[11].z, l(4.000000)
  49: add r2.w, cb3[9].w, -cb3[10].x
  50: add r4.z, cb3[9].w, cb3[10].x
  51: add r4.z, -r2.w, r4.z
  52: add r2.y, -r2.w, r2.y
  53: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  54: mul_sat r2.y, r2.w, r2.y
  55: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  56: mul r2.y, r2.y, r2.y
  57: mul r2.y, r2.y, r2.w
  58: mul r1.w, r1.w, r2.y
  59: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  60: mad r4.z, r1.w, l(0.500000), l(0.500000)
  61: movc r1.w, r2.y, r4.z, r1.w
  62: ne r2.y, cb3[10].y, l(0.000000)
  63: sincos r5.x, r6.x, cb3[10].y
  64: mov r7.x, -r5.x
  65: mov r7.y, r6.x
  66: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  67: mov r7.z, r5.x
  68: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  69: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  70: add r2.y, -cb0[6].y, cb1[1].y
  71: lt r2.y, r2.y, l(0.000000)
  72: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  73: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  74: mul r5.x, r2.y, r5.x
  75: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  76: mul r2.y, r2.y, r4.z
  77: lt r2.y, l(0.000000), r2.y
  78: movc r2.x, r2.y, r3.x, r2.x
  79: ge r2.y, cb3[10].z, l(1.000000)
  80: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  81: mad r2.y, r2.y, r5.x, l(0.500000)
  82: ge r3.x, r2.y, -r2.y
  83: movc r3.x, r3.x, l(1.000000), l(-1.000000)
  84: mul r2.y, r2.y, r3.x
  85: frc r2.y, r2.y
  86: mul r2.y, r2.y, r3.x
  87: ge r2.x, r2.x, r2.y
  88: and r2.x, r2.x, l(0x3f800000)
  89: movc r1.w, r2.w, r2.x, r1.w
  90: add r2.x, r4.x, l(-1.000000)
  91: mad r2.x, cb3[10].w, r2.x, l(1.000000)
  92: movc r2.x, r4.y, l(1.000000), r2.x
  93: mul r1.w, r1.w, r2.x
  94: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
  95: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
  96: mul r2.xyz, r2.zzzz, r2.xywx
  97: mov_sat r4.xyz, cb0[7].xyzx
  98: mul r2.xyz, r2.xyzx, r4.xyzx
  99: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 100: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 101: max r2.xyz, r2.xyzx, r3.yzwy
 102: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 103: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 104: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 105: mov o0.w, r0.w
 106: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 141 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  42: add r5.x, -cb3[27].x, l(1.000000)
  43: mad r4.w, r4.w, cb3[27].x, r5.x
  44: ge r5.x, l(0.000000), r5.z
  45: ge r5.y, r5.z, l(1.000000)
  46: or r5.x, r5.y, r5.x
  47: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  48: min r5.z, cb2[11].z, l(4.000000)
  49: add r5.w, cb4[9].w, -cb4[10].x
  50: add r6.x, cb4[9].w, cb4[10].x
  51: add r6.x, -r5.w, r6.x
  52: add r5.y, -r5.w, r5.y
  53: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  54: mul_sat r5.y, r5.y, r6.x
  55: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  56: mul r5.y, r5.y, r5.y
  57: mul r5.y, r5.y, r6.y
  58: mul r5.y, r1.w, r5.y
  59: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  60: mad r6.w, r5.y, l(0.500000), l(0.500000)
  61: movc r5.y, r6.y, r6.w, r5.y
  62: ne r6.w, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  70: add r7.z, -cb0[6].y, cb2[1].y
  71: lt r7.z, r7.z, l(0.000000)
  72: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  73: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  74: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  75: mul r7.xw, r7.zzzz, r7.xxxw
  76: lt r7.x, l(0.000000), r7.x
  77: movc r7.x, r7.x, r3.x, r2.x
  78: ge r7.y, cb4[10].z, l(1.000000)
  79: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  80: mad r7.z, r7.y, r7.w, l(0.500000)
  81: ge r7.w, r7.z, -r7.z
  82: movc r7.w, r7.w, l(1.000000), l(-1.000000)
  83: mul r7.z, r7.w, r7.z
  84: frc r7.z, r7.z
  85: mul r7.z, r7.z, r7.w
  86: ge r7.x, r7.x, r7.z
  87: and r7.x, r7.x, l(0x3f800000)
  88: movc r5.y, r6.z, r7.x, r5.y
  89: add r4.w, r4.w, l(-1.000000)
  90: mad r4.w, cb4[10].w, r4.w, l(1.000000)
  91: movc r4.w, r5.x, l(1.000000), r4.w
  92: mul r4.w, r4.w, r5.y
  93: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
  94: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
  95: mul r5.xyz, r5.zzzz, r8.xyzx
  96: mov_sat r8.xyz, cb0[7].xyzx
  97: min r4.w, cb0[11].x, cb2[11].y
  98: ftoi r4.w, r4.w
  99: mov r10.xyz, l(0,0,0,0)
 100: mov r8.w, l(0)
 101: loop 
 102:   ige r9.w, r8.w, r4.w
 103:   breakc_nz r9.w
 104:   ushr r9.w, r8.w, l(2)
 105:   and r10.w, r8.w, l(3)
 106:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 107:   ftoi r9.w, r9.w
 108:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 109:   dp3 r10.w, r11.xyzx, r11.xyzx
 110:   max r10.w, r10.w, l(0.000061)
 111:   rsq r11.w, r10.w
 112:   mul r12.xyz, r11.wwww, r11.xyzx
 113:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 114:   mul r10.w, r10.w, cb1[r9.w + 512].x
 115:   mad r10.w, -r10.w, r10.w, l(1.000000)
 116:   max r10.w, r10.w, l(0.000000)
 117:   mul r10.w, r10.w, r10.w
 118:   mul r10.w, r10.w, r11.x
 119:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 120:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 121:   mul r11.x, r11.x, r11.x
 122:   mul r10.w, r10.w, r11.x
 123:   ftoi r11.x, cb3[r9.w + 33].w
 124:   ige r11.z, r11.x, l(0)
 125:   if_nz r11.z
 126:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 127:     if_nz r11.z
 128:       round_z r11.z, cb3[r9.w + 33].w
 129:       add r11.z, r11.z, l(1.000000)
 130:       ftoi r11.x, r11.z
 131:     endif 
 132:     ishl r11.x, r11.x, l(2)
 133:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 134:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 135:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 136:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 137:     div r13.xyz, r13.xyzx, r13.wwww
 138:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 139:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 140:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 141:     ge r11.z, l(0.000000), r13.z
 142:     ge r12.w, r13.z, l(1.000000)
 143:     or r11.z, r11.z, r12.w
 144:     movc r11.x, r11.z, l(1.000000), r11.x
 145:   else 
 146:     mov r11.x, l(1.000000)
 147:   endif 
 148:   dp3 r11.z, r2.yzwy, r12.xyzx
 149:   min r10.w, r10.w, l(4.000000)
 150:   add r11.z, -r5.w, r11.z
 151:   mul_sat r11.z, r6.x, r11.z
 152:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 153:   mul r11.z, r11.z, r11.z
 154:   mul r11.z, r11.z, r12.y
 155:   mul r11.z, r1.w, r11.z
 156:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 157:   movc r11.z, r6.y, r12.y, r11.z
 158:   dp2 r13.x, r12.zxzz, r9.xyxx
 159:   dp2 r13.y, r12.zxzz, r9.yzyy
 160:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 161:   mad r11.y, -r11.y, r11.w, cb2[1].y
 162:   lt r11.y, r11.y, l(0.000000)
 163:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 164:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 165:   mul r11.w, r11.y, r11.w
 166:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 167:   mul r11.y, r11.y, r12.x
 168:   lt r11.y, l(0.000000), r11.y
 169:   movc r11.y, r11.y, r3.x, r2.x
 170:   mad r11.w, r7.y, r11.w, l(0.500000)
 171:   ge r12.x, r11.w, -r11.w
 172:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 173:   mul r11.w, r11.w, r12.x
 174:   frc r11.w, r11.w
 175:   mul r11.w, r11.w, r12.x
 176:   ge r11.y, r11.y, r11.w
 177:   and r11.y, r11.y, l(0x3f800000)
 178:   movc r11.y, r6.z, r11.y, r11.z
 179:   add r11.x, r11.x, l(-1.000000)
 180:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 181:   mul r11.x, r11.x, r11.y
 182:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 183:   mul r11.xyz, r10.wwww, r11.xyzx
 184:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 185:   mul r11.xyz, r11.xyzx, r12.xyzx
 186:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 187:   iadd r8.w, r8.w, l(1)
 188: endloop 
 189: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 190: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 191: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 192: max r2.xyz, r2.xyzx, r3.yzwy
 193: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 194: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 195: mov o0.w, r0.w
 196: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 142 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  42: add r5.x, -cb3[27].x, l(1.000000)
  43: mad r4.w, r4.w, cb3[27].x, r5.x
  44: ge r5.x, l(0.000000), r5.z
  45: ge r5.y, r5.z, l(1.000000)
  46: or r5.x, r5.y, r5.x
  47: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  48: min r5.z, cb2[11].z, l(4.000000)
  49: add r5.w, cb4[9].w, -cb4[10].x
  50: add r6.x, cb4[9].w, cb4[10].x
  51: add r6.x, -r5.w, r6.x
  52: add r5.y, -r5.w, r5.y
  53: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  54: mul_sat r5.y, r5.y, r6.x
  55: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  56: mul r5.y, r5.y, r5.y
  57: mul r5.y, r5.y, r6.y
  58: mul r5.y, r1.w, r5.y
  59: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  60: mad r6.w, r5.y, l(0.500000), l(0.500000)
  61: movc r5.y, r6.y, r6.w, r5.y
  62: ne r6.w, cb4[10].y, l(0.000000)
  63: sincos r7.x, r8.x, cb4[10].y
  64: mov r9.x, -r7.x
  65: mov r9.y, r8.x
  66: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  67: mov r9.z, r7.x
  68: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  69: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  70: add r7.z, -cb0[6].y, cb2[1].y
  71: lt r7.z, r7.z, l(0.000000)
  72: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  73: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  74: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  75: mul r7.xw, r7.zzzz, r7.xxxw
  76: lt r7.x, l(0.000000), r7.x
  77: movc r7.x, r7.x, r3.x, r2.x
  78: ge r7.y, cb4[10].z, l(1.000000)
  79: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  80: mad r7.z, r7.y, r7.w, l(0.500000)
  81: ge r7.w, r7.z, -r7.z
  82: movc r7.w, r7.w, l(1.000000), l(-1.000000)
  83: mul r7.z, r7.w, r7.z
  84: frc r7.z, r7.z
  85: mul r7.z, r7.z, r7.w
  86: ge r7.x, r7.x, r7.z
  87: and r7.x, r7.x, l(0x3f800000)
  88: movc r5.y, r6.z, r7.x, r5.y
  89: add r4.w, r4.w, l(-1.000000)
  90: mad r4.w, cb4[10].w, r4.w, l(1.000000)
  91: movc r4.w, r5.x, l(1.000000), r4.w
  92: mul r4.w, r4.w, r5.y
  93: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
  94: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
  95: mul r5.xyz, r5.zzzz, r8.xyzx
  96: mov_sat r8.xyz, cb0[7].xyzx
  97: min r4.w, cb0[11].x, cb2[11].y
  98: ftoi r4.w, r4.w
  99: mov r10.xyz, l(0,0,0,0)
 100: mov r8.w, l(0)
 101: loop 
 102:   ige r9.w, r8.w, r4.w
 103:   breakc_nz r9.w
 104:   ushr r9.w, r8.w, l(2)
 105:   and r10.w, r8.w, l(3)
 106:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 107:   ftoi r9.w, r9.w
 108:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 109:   dp3 r10.w, r11.xyzx, r11.xyzx
 110:   max r10.w, r10.w, l(0.000061)
 111:   rsq r11.w, r10.w
 112:   mul r12.xyz, r11.wwww, r11.xyzx
 113:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 114:   mul r10.w, r10.w, cb1[r9.w + 512].x
 115:   mad r10.w, -r10.w, r10.w, l(1.000000)
 116:   max r10.w, r10.w, l(0.000000)
 117:   mul r10.w, r10.w, r10.w
 118:   mul r10.w, r10.w, r11.x
 119:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 120:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 121:   mul r11.x, r11.x, r11.x
 122:   mul r10.w, r10.w, r11.x
 123:   ftoi r11.x, cb3[r9.w + 33].w
 124:   ige r11.z, r11.x, l(0)
 125:   if_nz r11.z
 126:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 127:     if_nz r11.z
 128:       round_z r11.z, cb3[r9.w + 33].w
 129:       add r11.z, r11.z, l(1.000000)
 130:       ftoi r11.x, r11.z
 131:     endif 
 132:     ishl r11.x, r11.x, l(2)
 133:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 134:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 135:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 136:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 137:     div r13.xyz, r13.xyzx, r13.wwww
 138:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 139:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 140:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 141:     ge r11.z, l(0.000000), r13.z
 142:     ge r12.w, r13.z, l(1.000000)
 143:     or r11.z, r11.z, r12.w
 144:     movc r11.x, r11.z, l(1.000000), r11.x
 145:   else 
 146:     mov r11.x, l(1.000000)
 147:   endif 
 148:   dp3 r11.z, r2.yzwy, r12.xyzx
 149:   min r10.w, r10.w, l(4.000000)
 150:   add r11.z, -r5.w, r11.z
 151:   mul_sat r11.z, r6.x, r11.z
 152:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 153:   mul r11.z, r11.z, r11.z
 154:   mul r11.z, r11.z, r12.y
 155:   mul r11.z, r1.w, r11.z
 156:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 157:   movc r11.z, r6.y, r12.y, r11.z
 158:   dp2 r13.x, r12.zxzz, r9.xyxx
 159:   dp2 r13.y, r12.zxzz, r9.yzyy
 160:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 161:   mad r11.y, -r11.y, r11.w, cb2[1].y
 162:   lt r11.y, r11.y, l(0.000000)
 163:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 164:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 165:   mul r11.w, r11.y, r11.w
 166:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 167:   mul r11.y, r11.y, r12.x
 168:   lt r11.y, l(0.000000), r11.y
 169:   movc r11.y, r11.y, r3.x, r2.x
 170:   mad r11.w, r7.y, r11.w, l(0.500000)
 171:   ge r12.x, r11.w, -r11.w
 172:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 173:   mul r11.w, r11.w, r12.x
 174:   frc r11.w, r11.w
 175:   mul r11.w, r11.w, r12.x
 176:   ge r11.y, r11.y, r11.w
 177:   and r11.y, r11.y, l(0x3f800000)
 178:   movc r11.y, r6.z, r11.y, r11.z
 179:   add r11.x, r11.x, l(-1.000000)
 180:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 181:   mul r11.x, r11.x, r11.y
 182:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 183:   mul r11.xyz, r10.wwww, r11.xyzx
 184:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 185:   mul r11.xyz, r11.xyzx, r12.xyzx
 186:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 187:   iadd r8.w, r8.w, l(1)
 188: endloop 
 189: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 190: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 191: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 192: max r2.xyz, r2.xyzx, r3.yzwy
 193: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 194: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 195: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 196: mov o0.w, r0.w
 197: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 90 math, 9 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 9
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb2[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb2[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  65: min r2.z, cb1[11].z, l(4.000000)
  66: add r2.w, cb3[9].w, -cb3[10].x
  67: add r4.z, cb3[9].w, cb3[10].x
  68: add r4.z, -r2.w, r4.z
  69: add r2.y, -r2.w, r2.y
  70: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  71: mul_sat r2.y, r2.w, r2.y
  72: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  73: mul r2.y, r2.y, r2.y
  74: mul r2.y, r2.y, r2.w
  75: mul r1.w, r1.w, r2.y
  76: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  77: mad r4.z, r1.w, l(0.500000), l(0.500000)
  78: movc r1.w, r2.y, r4.z, r1.w
  79: ne r2.y, cb3[10].y, l(0.000000)
  80: sincos r5.x, r6.x, cb3[10].y
  81: mov r7.x, -r5.x
  82: mov r7.y, r6.x
  83: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  84: mov r7.z, r5.x
  85: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  86: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  87: add r2.y, -cb0[6].y, cb1[1].y
  88: lt r2.y, r2.y, l(0.000000)
  89: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  90: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  91: mul r5.x, r2.y, r5.x
  92: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  93: mul r2.y, r2.y, r4.z
  94: lt r2.y, l(0.000000), r2.y
  95: movc r2.x, r2.y, r3.x, r2.x
  96: ge r2.y, cb3[10].z, l(1.000000)
  97: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  98: mad r2.y, r2.y, r5.x, l(0.500000)
  99: ge r3.x, r2.y, -r2.y
 100: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 101: mul r2.y, r2.y, r3.x
 102: frc r2.y, r2.y
 103: mul r2.y, r2.y, r3.x
 104: ge r2.x, r2.x, r2.y
 105: and r2.x, r2.x, l(0x3f800000)
 106: movc r1.w, r2.w, r2.x, r1.w
 107: add r2.x, r4.x, l(-1.000000)
 108: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 109: movc r2.x, r4.y, l(1.000000), r2.x
 110: mul r1.w, r1.w, r2.x
 111: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 112: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 113: mul r2.xyz, r2.zzzz, r2.xywx
 114: mov_sat r4.xyz, cb0[7].xyzx
 115: mul r2.xyz, r2.xyzx, r4.xyzx
 116: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 117: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 118: max r2.xyz, r2.xyzx, r3.yzwy
 119: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 120: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 121: mov o0.w, r0.w
 122: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 91 math, 9 temp registers, 5 textures, 4 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 9
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: sample_c_lz r4.x, r4.xyxx, t4.xxxx, s0, r4.z
  59: add r4.y, -cb2[27].x, l(1.000000)
  60: mad r4.x, r4.x, cb2[27].x, r4.y
  61: ge r4.y, l(0.000000), r4.z
  62: ge r4.z, r4.z, l(1.000000)
  63: or r4.y, r4.z, r4.y
  64: dp3 r2.y, r2.yzwy, cb0[6].xyzx
  65: min r2.z, cb1[11].z, l(4.000000)
  66: add r2.w, cb3[9].w, -cb3[10].x
  67: add r4.z, cb3[9].w, cb3[10].x
  68: add r4.z, -r2.w, r4.z
  69: add r2.y, -r2.w, r2.y
  70: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
  71: mul_sat r2.y, r2.w, r2.y
  72: mad r2.w, r2.y, l(-2.000000), l(3.000000)
  73: mul r2.y, r2.y, r2.y
  74: mul r2.y, r2.y, r2.w
  75: mul r1.w, r1.w, r2.y
  76: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
  77: mad r4.z, r1.w, l(0.500000), l(0.500000)
  78: movc r1.w, r2.y, r4.z, r1.w
  79: ne r2.y, cb3[10].y, l(0.000000)
  80: sincos r5.x, r6.x, cb3[10].y
  81: mov r7.x, -r5.x
  82: mov r7.y, r6.x
  83: dp2 r6.x, cb0[6].zxzz, r7.xyxx
  84: mov r7.z, r5.x
  85: dp2 r6.y, cb0[6].zxzz, r7.yzyy
  86: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
  87: add r2.y, -cb0[6].y, cb1[1].y
  88: lt r2.y, r2.y, l(0.000000)
  89: movc r2.y, r2.y, l(1.000000), l(-1.000000)
  90: dp2 r5.x, cb1[2].xzxx, r4.zwzz
  91: mul r5.x, r2.y, r5.x
  92: dp2 r4.z, cb1[0].xzxx, r4.zwzz
  93: mul r2.y, r2.y, r4.z
  94: lt r2.y, l(0.000000), r2.y
  95: movc r2.x, r2.y, r3.x, r2.x
  96: ge r2.y, cb3[10].z, l(1.000000)
  97: movc r2.y, r2.y, l(0.500000), l(-0.500000)
  98: mad r2.y, r2.y, r5.x, l(0.500000)
  99: ge r3.x, r2.y, -r2.y
 100: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 101: mul r2.y, r2.y, r3.x
 102: frc r2.y, r2.y
 103: mul r2.y, r2.y, r3.x
 104: ge r2.x, r2.x, r2.y
 105: and r2.x, r2.x, l(0x3f800000)
 106: movc r1.w, r2.w, r2.x, r1.w
 107: add r2.x, r4.x, l(-1.000000)
 108: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 109: movc r2.x, r4.y, l(1.000000), r2.x
 110: mul r1.w, r1.w, r2.x
 111: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 112: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 113: mul r2.xyz, r2.zzzz, r2.xywx
 114: mov_sat r4.xyz, cb0[7].xyzx
 115: mul r2.xyz, r2.xyzx, r4.xyzx
 116: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 117: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 118: max r2.xyz, r2.xyzx, r3.yzwy
 119: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 120: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 121: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 122: mov o0.w, r0.w
 123: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 156 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r5.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r5.xyz, r5.xyzx, cb3[r4.w + 3].xyzx
  58: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  59: add r5.x, -cb3[27].x, l(1.000000)
  60: mad r4.w, r4.w, cb3[27].x, r5.x
  61: ge r5.x, l(0.000000), r5.z
  62: ge r5.y, r5.z, l(1.000000)
  63: or r5.x, r5.y, r5.x
  64: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  65: min r5.z, cb2[11].z, l(4.000000)
  66: add r5.w, cb4[9].w, -cb4[10].x
  67: add r6.x, cb4[9].w, cb4[10].x
  68: add r6.x, -r5.w, r6.x
  69: add r5.y, -r5.w, r5.y
  70: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  71: mul_sat r5.y, r5.y, r6.x
  72: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  73: mul r5.y, r5.y, r5.y
  74: mul r5.y, r5.y, r6.y
  75: mul r5.y, r1.w, r5.y
  76: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  77: mad r6.w, r5.y, l(0.500000), l(0.500000)
  78: movc r5.y, r6.y, r6.w, r5.y
  79: ne r6.w, cb4[10].y, l(0.000000)
  80: sincos r7.x, r8.x, cb4[10].y
  81: mov r9.x, -r7.x
  82: mov r9.y, r8.x
  83: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  84: mov r9.z, r7.x
  85: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  86: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  87: add r7.z, -cb0[6].y, cb2[1].y
  88: lt r7.z, r7.z, l(0.000000)
  89: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  90: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  91: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  92: mul r7.xw, r7.zzzz, r7.xxxw
  93: lt r7.x, l(0.000000), r7.x
  94: movc r7.x, r7.x, r3.x, r2.x
  95: ge r7.y, cb4[10].z, l(1.000000)
  96: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  97: mad r7.z, r7.y, r7.w, l(0.500000)
  98: ge r7.w, r7.z, -r7.z
  99: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 100: mul r7.z, r7.w, r7.z
 101: frc r7.z, r7.z
 102: mul r7.z, r7.z, r7.w
 103: ge r7.x, r7.x, r7.z
 104: and r7.x, r7.x, l(0x3f800000)
 105: movc r5.y, r6.z, r7.x, r5.y
 106: add r4.w, r4.w, l(-1.000000)
 107: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 108: movc r4.w, r5.x, l(1.000000), r4.w
 109: mul r4.w, r4.w, r5.y
 110: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 111: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 112: mul r5.xyz, r5.zzzz, r8.xyzx
 113: mov_sat r8.xyz, cb0[7].xyzx
 114: min r4.w, cb0[11].x, cb2[11].y
 115: ftoi r4.w, r4.w
 116: mov r10.xyz, l(0,0,0,0)
 117: mov r8.w, l(0)
 118: loop 
 119:   ige r9.w, r8.w, r4.w
 120:   breakc_nz r9.w
 121:   ushr r9.w, r8.w, l(2)
 122:   and r10.w, r8.w, l(3)
 123:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 124:   ftoi r9.w, r9.w
 125:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 126:   dp3 r10.w, r11.xyzx, r11.xyzx
 127:   max r10.w, r10.w, l(0.000061)
 128:   rsq r11.w, r10.w
 129:   mul r12.xyz, r11.wwww, r11.xyzx
 130:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 131:   mul r10.w, r10.w, cb1[r9.w + 512].x
 132:   mad r10.w, -r10.w, r10.w, l(1.000000)
 133:   max r10.w, r10.w, l(0.000000)
 134:   mul r10.w, r10.w, r10.w
 135:   mul r10.w, r10.w, r11.x
 136:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 137:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 138:   mul r11.x, r11.x, r11.x
 139:   mul r10.w, r10.w, r11.x
 140:   ftoi r11.x, cb3[r9.w + 33].w
 141:   ige r11.z, r11.x, l(0)
 142:   if_nz r11.z
 143:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 144:     if_nz r11.z
 145:       round_z r11.z, cb3[r9.w + 33].w
 146:       add r11.z, r11.z, l(1.000000)
 147:       ftoi r11.x, r11.z
 148:     endif 
 149:     ishl r11.x, r11.x, l(2)
 150:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 151:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 152:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 153:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 154:     div r13.xyz, r13.xyzx, r13.wwww
 155:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 156:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 157:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 158:     ge r11.z, l(0.000000), r13.z
 159:     ge r12.w, r13.z, l(1.000000)
 160:     or r11.z, r11.z, r12.w
 161:     movc r11.x, r11.z, l(1.000000), r11.x
 162:   else 
 163:     mov r11.x, l(1.000000)
 164:   endif 
 165:   dp3 r11.z, r2.yzwy, r12.xyzx
 166:   min r10.w, r10.w, l(4.000000)
 167:   add r11.z, -r5.w, r11.z
 168:   mul_sat r11.z, r6.x, r11.z
 169:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 170:   mul r11.z, r11.z, r11.z
 171:   mul r11.z, r11.z, r12.y
 172:   mul r11.z, r1.w, r11.z
 173:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 174:   movc r11.z, r6.y, r12.y, r11.z
 175:   dp2 r13.x, r12.zxzz, r9.xyxx
 176:   dp2 r13.y, r12.zxzz, r9.yzyy
 177:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 178:   mad r11.y, -r11.y, r11.w, cb2[1].y
 179:   lt r11.y, r11.y, l(0.000000)
 180:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 181:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 182:   mul r11.w, r11.y, r11.w
 183:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 184:   mul r11.y, r11.y, r12.x
 185:   lt r11.y, l(0.000000), r11.y
 186:   movc r11.y, r11.y, r3.x, r2.x
 187:   mad r11.w, r7.y, r11.w, l(0.500000)
 188:   ge r12.x, r11.w, -r11.w
 189:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 190:   mul r11.w, r11.w, r12.x
 191:   frc r11.w, r11.w
 192:   mul r11.w, r11.w, r12.x
 193:   ge r11.y, r11.y, r11.w
 194:   and r11.y, r11.y, l(0x3f800000)
 195:   movc r11.y, r6.z, r11.y, r11.z
 196:   add r11.x, r11.x, l(-1.000000)
 197:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 198:   mul r11.x, r11.x, r11.y
 199:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 200:   mul r11.xyz, r10.wwww, r11.xyzx
 201:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 202:   mul r11.xyz, r11.xyzx, r12.xyzx
 203:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 204:   iadd r8.w, r8.w, l(1)
 205: endloop 
 206: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 207: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 208: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 209: max r2.xyz, r2.xyzx, r3.yzwy
 210: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 211: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 212: mov o0.w, r0.w
 213: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 157 math, 14 temp registers, 5 textures, 8 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowParams at 432
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 14
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r5.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r5.xyz, r5.xyzx, cb3[r4.w + 3].xyzx
  58: sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
  59: add r5.x, -cb3[27].x, l(1.000000)
  60: mad r4.w, r4.w, cb3[27].x, r5.x
  61: ge r5.x, l(0.000000), r5.z
  62: ge r5.y, r5.z, l(1.000000)
  63: or r5.x, r5.y, r5.x
  64: dp3 r5.y, r2.yzwy, cb0[6].xyzx
  65: min r5.z, cb2[11].z, l(4.000000)
  66: add r5.w, cb4[9].w, -cb4[10].x
  67: add r6.x, cb4[9].w, cb4[10].x
  68: add r6.x, -r5.w, r6.x
  69: add r5.y, -r5.w, r5.y
  70: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
  71: mul_sat r5.y, r5.y, r6.x
  72: mad r6.y, r5.y, l(-2.000000), l(3.000000)
  73: mul r5.y, r5.y, r5.y
  74: mul r5.y, r5.y, r6.y
  75: mul r5.y, r1.w, r5.y
  76: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
  77: mad r6.w, r5.y, l(0.500000), l(0.500000)
  78: movc r5.y, r6.y, r6.w, r5.y
  79: ne r6.w, cb4[10].y, l(0.000000)
  80: sincos r7.x, r8.x, cb4[10].y
  81: mov r9.x, -r7.x
  82: mov r9.y, r8.x
  83: dp2 r8.x, cb0[6].zxzz, r9.xyxx
  84: mov r9.z, r7.x
  85: dp2 r8.y, cb0[6].zxzz, r9.yzyy
  86: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
  87: add r7.z, -cb0[6].y, cb2[1].y
  88: lt r7.z, r7.z, l(0.000000)
  89: movc r7.z, r7.z, l(1.000000), l(-1.000000)
  90: dp2 r7.w, cb2[2].xzxx, r7.xyxx
  91: dp2 r7.x, cb2[0].xzxx, r7.xyxx
  92: mul r7.xw, r7.zzzz, r7.xxxw
  93: lt r7.x, l(0.000000), r7.x
  94: movc r7.x, r7.x, r3.x, r2.x
  95: ge r7.y, cb4[10].z, l(1.000000)
  96: movc r7.y, r7.y, l(0.500000), l(-0.500000)
  97: mad r7.z, r7.y, r7.w, l(0.500000)
  98: ge r7.w, r7.z, -r7.z
  99: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 100: mul r7.z, r7.w, r7.z
 101: frc r7.z, r7.z
 102: mul r7.z, r7.z, r7.w
 103: ge r7.x, r7.x, r7.z
 104: and r7.x, r7.x, l(0x3f800000)
 105: movc r5.y, r6.z, r7.x, r5.y
 106: add r4.w, r4.w, l(-1.000000)
 107: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 108: movc r4.w, r5.x, l(1.000000), r4.w
 109: mul r4.w, r4.w, r5.y
 110: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 111: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 112: mul r5.xyz, r5.zzzz, r8.xyzx
 113: mov_sat r8.xyz, cb0[7].xyzx
 114: min r4.w, cb0[11].x, cb2[11].y
 115: ftoi r4.w, r4.w
 116: mov r10.xyz, l(0,0,0,0)
 117: mov r8.w, l(0)
 118: loop 
 119:   ige r9.w, r8.w, r4.w
 120:   breakc_nz r9.w
 121:   ushr r9.w, r8.w, l(2)
 122:   and r10.w, r8.w, l(3)
 123:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 124:   ftoi r9.w, r9.w
 125:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 126:   dp3 r10.w, r11.xyzx, r11.xyzx
 127:   max r10.w, r10.w, l(0.000061)
 128:   rsq r11.w, r10.w
 129:   mul r12.xyz, r11.wwww, r11.xyzx
 130:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 131:   mul r10.w, r10.w, cb1[r9.w + 512].x
 132:   mad r10.w, -r10.w, r10.w, l(1.000000)
 133:   max r10.w, r10.w, l(0.000000)
 134:   mul r10.w, r10.w, r10.w
 135:   mul r10.w, r10.w, r11.x
 136:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 137:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 138:   mul r11.x, r11.x, r11.x
 139:   mul r10.w, r10.w, r11.x
 140:   ftoi r11.x, cb3[r9.w + 33].w
 141:   ige r11.z, r11.x, l(0)
 142:   if_nz r11.z
 143:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 144:     if_nz r11.z
 145:       round_z r11.z, cb3[r9.w + 33].w
 146:       add r11.z, r11.z, l(1.000000)
 147:       ftoi r11.x, r11.z
 148:     endif 
 149:     ishl r11.x, r11.x, l(2)
 150:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 151:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 152:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 153:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 154:     div r13.xyz, r13.xyzx, r13.wwww
 155:     sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 156:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 157:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 158:     ge r11.z, l(0.000000), r13.z
 159:     ge r12.w, r13.z, l(1.000000)
 160:     or r11.z, r11.z, r12.w
 161:     movc r11.x, r11.z, l(1.000000), r11.x
 162:   else 
 163:     mov r11.x, l(1.000000)
 164:   endif 
 165:   dp3 r11.z, r2.yzwy, r12.xyzx
 166:   min r10.w, r10.w, l(4.000000)
 167:   add r11.z, -r5.w, r11.z
 168:   mul_sat r11.z, r6.x, r11.z
 169:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 170:   mul r11.z, r11.z, r11.z
 171:   mul r11.z, r11.z, r12.y
 172:   mul r11.z, r1.w, r11.z
 173:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 174:   movc r11.z, r6.y, r12.y, r11.z
 175:   dp2 r13.x, r12.zxzz, r9.xyxx
 176:   dp2 r13.y, r12.zxzz, r9.yzyy
 177:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 178:   mad r11.y, -r11.y, r11.w, cb2[1].y
 179:   lt r11.y, r11.y, l(0.000000)
 180:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 181:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 182:   mul r11.w, r11.y, r11.w
 183:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 184:   mul r11.y, r11.y, r12.x
 185:   lt r11.y, l(0.000000), r11.y
 186:   movc r11.y, r11.y, r3.x, r2.x
 187:   mad r11.w, r7.y, r11.w, l(0.500000)
 188:   ge r12.x, r11.w, -r11.w
 189:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 190:   mul r11.w, r11.w, r12.x
 191:   frc r11.w, r11.w
 192:   mul r11.w, r11.w, r12.x
 193:   ge r11.y, r11.y, r11.w
 194:   and r11.y, r11.y, l(0x3f800000)
 195:   movc r11.y, r6.z, r11.y, r11.z
 196:   add r11.x, r11.x, l(-1.000000)
 197:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 198:   mul r11.x, r11.x, r11.y
 199:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 200:   mul r11.xyz, r10.wwww, r11.xyzx
 201:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 202:   mul r11.xyz, r11.xyzx, r12.xyzx
 203:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 204:   iadd r8.w, r8.w, l(1)
 205: endloop 
 206: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 207: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 208: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 209: max r2.xyz, r2.xyzx, r3.yzwy
 210: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 211: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 212: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 213: mov o0.w, r0.w
 214: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 185 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 276: mov o0.w, r0.w
 277: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 186 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], immediateIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb2[1].xyzx
  38: mad r4.xyw, cb2[0].xyxz, r4.xxxx, r5.xyxz
  39: mad r4.xyz, cb2[2].xyzx, r4.zzzz, r4.xywx
  40: add r4.xyz, r4.xyzx, cb2[3].xyzx
  41: lt r4.w, l(0.000000), cb2[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb2[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  46:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  47:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  48:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  49:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  50:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  51:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.x, cb2[27].y, l(2.000000)
  54:     if_nz r5.x
  55:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r5.xy, r5.xyxx
  57:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  58:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r7.xyzw, r6.xxzz, r6.xxzz
  60:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  62:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  65:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  67:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r9.z, r8.x
  75:       mov r9.w, r5.z
  76:       mov r7.z, r10.x
  77:       mov r7.w, r6.x
  78:       add r11.xyzw, r7.zwxz, r9.zwxz
  79:       mov r8.z, r9.y
  80:       mov r8.w, r5.w
  81:       mov r10.z, r7.y
  82:       mov r10.w, r6.z
  83:       add r6.xyz, r8.zywz, r10.zywz
  84:       div r7.xyz, r7.xzwx, r11.zwyz
  85:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r8.xyz, r10.zywz, r6.xyzx
  87:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
  89:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
  90:       mov r7.w, r8.x
  91:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
  92:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
  93:       mov r8.w, r7.y
  94:       mov r7.yw, r8.yyyz
  95:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
  96:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
  97:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
  98:       mul r12.xyzw, r6.xxxy, r11.zwyz
  99:       mul r13.xyzw, r6.yyzz, r11.xyzw
 100:       mul r5.x, r6.z, r11.y
 101:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 102:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 103:       mul r6.x, r6.x, r12.y
 104:       mad r5.y, r12.x, r5.y, r6.x
 105:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 106:       mad r5.y, r12.z, r5.z, r5.y
 107:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 108:       mad r5.y, r12.w, r5.z, r5.y
 109:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 110:       mad r5.y, r13.x, r5.z, r5.y
 111:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 112:       mad r5.y, r13.y, r5.z, r5.y
 113:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 114:       mad r5.y, r13.z, r5.z, r5.y
 115:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 116:       mad r5.y, r13.w, r5.z, r5.y
 117:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 118:       mad r4.w, r5.x, r5.z, r5.y
 119:     else 
 120:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r5.xy, r5.xyxx
 122:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 123:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r7.xyzw, r6.xxzz, r6.xxzz
 125:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 127:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 130:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 132:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r9.z, r6.y, l(0.081632)
 135:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r9.x, r10.y
 138:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r7.y, r6.x
 141:       mov r7.w, r8.y
 142:       add r9.xyzw, r7.xyzw, r9.xyzw
 143:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r8.y, r6.y
 146:       add r6.xyzw, r8.xyzw, r10.xyzw
 147:       div r7.xyzw, r7.xyzw, r9.xyzw
 148:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r8.xyzw, r8.xyzw, r6.xyzw
 150:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 152:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 153:       mov r10.xzw, r7.yyzw
 154:       mov r10.y, r8.x
 155:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 156:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 157:       mov r7.y, r10.y
 158:       mov r10.y, r8.z
 159:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 160:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 161:       mov r7.z, r10.y
 162:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 163:       mov r10.y, r8.w
 164:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 165:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 166:       mov r7.w, r10.y
 167:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 168:       mov r8.xzw, r10.xxzw
 169:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 170:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 171:       mov r8.x, r7.x
 172:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 173:       mul r16.xyzw, r6.xxxx, r9.xyzw
 174:       mul r17.xyzw, r6.yyyy, r9.xyzw
 175:       mul r18.xyzw, r6.zzzz, r9.xyzw
 176:       mul r6.xyzw, r6.wwww, r9.xyzw
 177:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 178:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 179:       mul r7.w, r7.w, r16.y
 180:       mad r7.x, r16.x, r7.x, r7.w
 181:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 182:       mad r5.z, r16.z, r5.z, r7.x
 183:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 184:       mad r5.z, r16.w, r5.w, r5.z
 185:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 186:       mad r5.z, r17.x, r5.w, r5.z
 187:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 188:       mad r5.z, r17.y, r5.w, r5.z
 189:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 190:       mad r5.z, r17.z, r5.w, r5.z
 191:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 192:       mad r5.z, r17.w, r5.w, r5.z
 193:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 194:       mad r5.z, r18.x, r5.w, r5.z
 195:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 196:       mad r5.z, r18.y, r5.w, r5.z
 197:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 198:       mad r5.z, r18.z, r5.w, r5.z
 199:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 200:       mad r5.z, r18.w, r5.w, r5.z
 201:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 202:       mad r5.z, r6.x, r5.w, r5.z
 203:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 204:       mad r5.z, r6.y, r5.w, r5.z
 205:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 206:       mad r5.z, r6.z, r5.w, r5.z
 207:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 208:       mad r4.w, r6.w, r5.x, r5.z
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 213: endif 
 214: add r4.x, -cb2[27].x, l(1.000000)
 215: mad r4.x, r4.w, cb2[27].x, r4.x
 216: ge r4.y, l(0.000000), r4.z
 217: ge r4.z, r4.z, l(1.000000)
 218: or r4.y, r4.z, r4.y
 219: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 220: min r2.z, cb1[11].z, l(4.000000)
 221: add r2.w, cb3[9].w, -cb3[10].x
 222: add r4.z, cb3[9].w, cb3[10].x
 223: add r4.z, -r2.w, r4.z
 224: add r2.y, -r2.w, r2.y
 225: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 226: mul_sat r2.y, r2.w, r2.y
 227: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 228: mul r2.y, r2.y, r2.y
 229: mul r2.y, r2.y, r2.w
 230: mul r1.w, r1.w, r2.y
 231: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 232: mad r4.z, r1.w, l(0.500000), l(0.500000)
 233: movc r1.w, r2.y, r4.z, r1.w
 234: ne r2.y, cb3[10].y, l(0.000000)
 235: sincos r5.x, r6.x, cb3[10].y
 236: mov r7.x, -r5.x
 237: mov r7.y, r6.x
 238: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 239: mov r7.z, r5.x
 240: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 241: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 242: add r2.y, -cb0[6].y, cb1[1].y
 243: lt r2.y, r2.y, l(0.000000)
 244: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 245: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 246: mul r5.x, r2.y, r5.x
 247: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 248: mul r2.y, r2.y, r4.z
 249: lt r2.y, l(0.000000), r2.y
 250: movc r2.x, r2.y, r3.x, r2.x
 251: ge r2.y, cb3[10].z, l(1.000000)
 252: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 253: mad r2.y, r2.y, r5.x, l(0.500000)
 254: ge r3.x, r2.y, -r2.y
 255: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 256: mul r2.y, r2.y, r3.x
 257: frc r2.y, r2.y
 258: mul r2.y, r2.y, r3.x
 259: ge r2.x, r2.x, r2.y
 260: and r2.x, r2.x, l(0x3f800000)
 261: movc r1.w, r2.w, r2.x, r1.w
 262: add r2.x, r4.x, l(-1.000000)
 263: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 264: movc r2.x, r4.y, l(1.000000), r2.x
 265: mul r1.w, r1.w, r2.x
 266: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 267: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 268: mul r2.xyz, r2.zzzz, r2.xywx
 269: mov_sat r4.xyz, cb0[7].xyzx
 270: mul r2.xyz, r2.xyzx, r4.xyzx
 271: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 272: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 273: max r2.xyz, r2.xyzx, r3.yzwy
 274: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 275: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 276: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 277: mov o0.w, r0.w
 278: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 361 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  46:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  47:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  48:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  49:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  50:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  51:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.w, cb3[27].y, l(2.000000)
  54:     if_nz r5.w
  55:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r6.xy, r6.xyxx
  57:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  58:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r8.xyzw, r7.xxzz, r7.xxzz
  60:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  62:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  65:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  67:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r10.z, r9.x
  75:       mov r10.w, r6.z
  76:       mov r8.z, r11.x
  77:       mov r8.w, r7.x
  78:       add r12.xyzw, r8.zwxz, r10.zwxz
  79:       mov r9.z, r10.y
  80:       mov r9.w, r6.w
  81:       mov r11.z, r8.y
  82:       mov r11.w, r7.z
  83:       add r7.xyz, r9.zywz, r11.zywz
  84:       div r8.xyz, r8.xzwx, r12.zwyz
  85:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r9.xyz, r11.zywz, r7.xyzx
  87:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
  89:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
  90:       mov r8.w, r9.x
  91:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
  92:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
  93:       mov r9.w, r8.y
  94:       mov r8.yw, r9.yyyz
  95:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
  96:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
  97:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
  98:       mul r13.xyzw, r7.xxxy, r12.zwyz
  99:       mul r14.xyzw, r7.yyzz, r12.xyzw
 100:       mul r5.w, r7.z, r12.y
 101:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 102:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 103:       mul r6.y, r6.y, r13.y
 104:       mad r6.x, r13.x, r6.x, r6.y
 105:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 106:       mad r6.x, r13.z, r6.y, r6.x
 107:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 108:       mad r6.x, r13.w, r6.y, r6.x
 109:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 110:       mad r6.x, r14.x, r6.y, r6.x
 111:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 112:       mad r6.x, r14.y, r6.y, r6.x
 113:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 114:       mad r6.x, r14.z, r6.y, r6.x
 115:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 116:       mad r6.x, r14.w, r6.y, r6.x
 117:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 118:       mad r4.w, r5.w, r6.y, r6.x
 119:     else 
 120:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r6.xy, r6.xyxx
 122:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 123:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r8.xyzw, r7.xxzz, r7.xxzz
 125:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 127:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 130:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 132:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r10.z, r7.y, l(0.081632)
 135:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r10.x, r11.y
 138:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r8.y, r7.x
 141:       mov r8.w, r9.y
 142:       add r10.xyzw, r8.xyzw, r10.xyzw
 143:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r9.y, r7.y
 146:       add r7.xyzw, r9.xyzw, r11.xyzw
 147:       div r8.xyzw, r8.xyzw, r10.xyzw
 148:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r9.xyzw, r9.xyzw, r7.xyzw
 150:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 152:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 153:       mov r11.xzw, r8.yyzw
 154:       mov r11.y, r9.x
 155:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 156:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 157:       mov r8.y, r11.y
 158:       mov r11.y, r9.z
 159:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 160:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 161:       mov r8.z, r11.y
 162:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 163:       mov r11.y, r9.w
 164:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 165:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 166:       mov r8.w, r11.y
 167:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 168:       mov r9.xzw, r11.xxzw
 169:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 170:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 171:       mov r9.x, r8.x
 172:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 173:       mul r17.xyzw, r7.xxxx, r10.xyzw
 174:       mul r18.xyzw, r7.yyyy, r10.xyzw
 175:       mul r19.xyzw, r7.zzzz, r10.xyzw
 176:       mul r7.xyzw, r7.wwww, r10.xyzw
 177:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 178:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 179:       mul r8.x, r8.x, r17.y
 180:       mad r5.w, r17.x, r5.w, r8.x
 181:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 182:       mad r5.w, r17.z, r6.z, r5.w
 183:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 184:       mad r5.w, r17.w, r6.z, r5.w
 185:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 186:       mad r5.w, r18.x, r6.z, r5.w
 187:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 188:       mad r5.w, r18.y, r6.z, r5.w
 189:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 190:       mad r5.w, r18.z, r6.z, r5.w
 191:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 192:       mad r5.w, r18.w, r6.z, r5.w
 193:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 194:       mad r5.w, r19.x, r6.z, r5.w
 195:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 196:       mad r5.w, r19.y, r6.z, r5.w
 197:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 198:       mad r5.w, r19.z, r6.z, r5.w
 199:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 200:       mad r5.w, r19.w, r6.z, r5.w
 201:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 202:       mad r5.w, r7.x, r6.z, r5.w
 203:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 204:       mad r5.w, r7.y, r6.z, r5.w
 205:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 206:       mad r5.w, r7.z, r6.z, r5.w
 207:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 208:       mad r4.w, r7.w, r6.x, r5.w
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 213: endif 
 214: add r5.x, -cb3[27].x, l(1.000000)
 215: mad r4.w, r4.w, cb3[27].x, r5.x
 216: ge r5.x, l(0.000000), r5.z
 217: ge r5.y, r5.z, l(1.000000)
 218: or r5.x, r5.y, r5.x
 219: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 220: min r5.z, cb2[11].z, l(4.000000)
 221: add r5.w, cb4[9].w, -cb4[10].x
 222: add r6.x, cb4[9].w, cb4[10].x
 223: add r6.x, -r5.w, r6.x
 224: add r5.y, -r5.w, r5.y
 225: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 226: mul_sat r5.y, r5.y, r6.x
 227: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 228: mul r5.y, r5.y, r5.y
 229: mul r5.y, r5.y, r6.y
 230: mul r5.y, r1.w, r5.y
 231: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 232: mad r6.w, r5.y, l(0.500000), l(0.500000)
 233: movc r5.y, r6.y, r6.w, r5.y
 234: ne r6.w, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 242: add r7.z, -cb0[6].y, cb2[1].y
 243: lt r7.z, r7.z, l(0.000000)
 244: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 245: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 246: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 247: mul r7.xw, r7.zzzz, r7.xxxw
 248: lt r7.x, l(0.000000), r7.x
 249: movc r7.x, r7.x, r3.x, r2.x
 250: ge r7.y, cb4[10].z, l(1.000000)
 251: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 252: mad r7.z, r7.y, r7.w, l(0.500000)
 253: ge r7.w, r7.z, -r7.z
 254: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 255: mul r7.z, r7.w, r7.z
 256: frc r7.z, r7.z
 257: mul r7.z, r7.z, r7.w
 258: ge r7.x, r7.x, r7.z
 259: and r7.x, r7.x, l(0x3f800000)
 260: movc r5.y, r6.z, r7.x, r5.y
 261: add r4.w, r4.w, l(-1.000000)
 262: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 263: movc r4.w, r5.x, l(1.000000), r4.w
 264: mul r4.w, r4.w, r5.y
 265: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 266: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 267: mul r5.xyz, r5.zzzz, r8.xyzx
 268: mov_sat r8.xyz, cb0[7].xyzx
 269: min r4.w, cb0[11].x, cb2[11].y
 270: ftoi r4.w, r4.w
 271: mov r10.xyz, l(0,0,0,0)
 272: mov r8.w, l(0)
 273: loop 
 274:   ige r9.w, r8.w, r4.w
 275:   breakc_nz r9.w
 276:   ushr r9.w, r8.w, l(2)
 277:   and r10.w, r8.w, l(3)
 278:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 279:   ftoi r9.w, r9.w
 280:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 281:   dp3 r10.w, r11.xyzx, r11.xyzx
 282:   max r10.w, r10.w, l(0.000061)
 283:   rsq r11.w, r10.w
 284:   mul r12.xyz, r11.wwww, r11.xyzx
 285:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 286:   mul r10.w, r10.w, cb1[r9.w + 512].x
 287:   mad r10.w, -r10.w, r10.w, l(1.000000)
 288:   max r10.w, r10.w, l(0.000000)
 289:   mul r10.w, r10.w, r10.w
 290:   mul r10.w, r10.w, r11.x
 291:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 292:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 293:   mul r11.x, r11.x, r11.x
 294:   mul r10.w, r10.w, r11.x
 295:   ftoi r11.x, cb3[r9.w + 33].w
 296:   ige r11.z, r11.x, l(0)
 297:   if_nz r11.z
 298:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 299:     if_nz r11.z
 300:       round_z r11.z, cb3[r9.w + 33].w
 301:       add r11.z, r11.z, l(1.000000)
 302:       ftoi r11.x, r11.z
 303:     endif 
 304:     ishl r11.x, r11.x, l(2)
 305:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 306:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 307:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 308:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 309:     div r13.xyz, r13.xyzx, r13.wwww
 310:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 311:     if_nz r11.x
 312:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 313:       if_nz r11.x
 314:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 315:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 316:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 317:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 318:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 319:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 320:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 321:       else 
 322:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 323:         if_nz r11.z
 324:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 325:           round_ni r14.xy, r14.xyxx
 326:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 327:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 328:           mul r16.xyzw, r15.xxzz, r15.xxzz
 329:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 330:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 331:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 332:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 333:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 334:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 335:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 336:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 337:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 338:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 339:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 340:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 341:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 342:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 343:           mov r18.z, r17.x
 344:           mov r18.w, r14.z
 345:           mov r16.z, r19.x
 346:           mov r16.w, r15.x
 347:           add r20.xyzw, r16.zwxz, r18.zwxz
 348:           mov r17.z, r18.y
 349:           mov r17.w, r14.w
 350:           mov r19.z, r16.y
 351:           mov r19.w, r15.z
 352:           add r15.xyz, r17.zywz, r19.zywz
 353:           div r16.xyz, r16.xzwx, r20.zwyz
 354:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 355:           div r17.xyz, r19.zywz, r15.xyzx
 356:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 357:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 358:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 359:           mov r16.w, r17.x
 360:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 361:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 362:           mov r17.w, r16.y
 363:           mov r16.yw, r17.yyyz
 364:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 365:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 366:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 367:           mul r21.xyzw, r15.xxxy, r20.zwyz
 368:           mul r22.xyzw, r15.yyzz, r20.xyzw
 369:           mul r11.z, r15.z, r20.y
 370:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 371:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 372:           mul r13.w, r13.w, r21.y
 373:           mad r12.w, r21.x, r12.w, r13.w
 374:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 375:           mad r12.w, r21.z, r13.w, r12.w
 376:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 377:           mad r12.w, r21.w, r13.w, r12.w
 378:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 379:           mad r12.w, r22.x, r13.w, r12.w
 380:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 381:           mad r12.w, r22.y, r13.w, r12.w
 382:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 383:           mad r12.w, r22.z, r13.w, r12.w
 384:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 385:           mad r12.w, r22.w, r13.w, r12.w
 386:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 387:           mad r11.x, r11.z, r13.w, r12.w
 388:         else 
 389:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 390:           round_ni r14.xy, r14.xyxx
 391:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 392:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 393:           mul r16.xyzw, r15.xxzz, r15.xxzz
 394:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 395:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 396:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 397:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 398:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 399:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 400:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 401:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 402:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 403:           mul r18.z, r15.y, l(0.081632)
 404:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 405:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 406:           mov r18.x, r19.y
 407:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 408:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 409:           mov r16.y, r15.x
 410:           mov r16.w, r17.y
 411:           add r18.xyzw, r16.xyzw, r18.xyzw
 412:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 413:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 414:           mov r17.y, r15.y
 415:           add r15.xyzw, r17.xyzw, r19.xyzw
 416:           div r16.xyzw, r16.xyzw, r18.xyzw
 417:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 418:           div r17.xyzw, r17.xyzw, r15.xyzw
 419:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 420:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 421:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 422:           mov r19.xzw, r16.yyzw
 423:           mov r19.y, r17.x
 424:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 425:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 426:           mov r16.y, r19.y
 427:           mov r19.y, r17.z
 428:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 429:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 430:           mov r16.z, r19.y
 431:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 432:           mov r19.y, r17.w
 433:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 434:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 435:           mov r16.w, r19.y
 436:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 437:           mov r17.xzw, r19.xxzw
 438:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 439:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 440:           mov r17.x, r16.x
 441:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 442:           mul r25.xyzw, r15.xxxx, r18.xyzw
 443:           mul r26.xyzw, r15.yyyy, r18.xyzw
 444:           mul r27.xyzw, r15.zzzz, r18.xyzw
 445:           mul r15.xyzw, r15.wwww, r18.xyzw
 446:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 447:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 448:           mul r12.w, r12.w, r25.y
 449:           mad r11.z, r25.x, r11.z, r12.w
 450:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 451:           mad r11.z, r25.z, r12.w, r11.z
 452:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 453:           mad r11.z, r25.w, r12.w, r11.z
 454:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 455:           mad r11.z, r26.x, r12.w, r11.z
 456:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 457:           mad r11.z, r26.y, r12.w, r11.z
 458:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 459:           mad r11.z, r26.z, r12.w, r11.z
 460:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 461:           mad r11.z, r26.w, r12.w, r11.z
 462:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 463:           mad r11.z, r27.x, r12.w, r11.z
 464:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 465:           mad r11.z, r27.y, r12.w, r11.z
 466:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 467:           mad r11.z, r27.z, r12.w, r11.z
 468:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 469:           mad r11.z, r27.w, r12.w, r11.z
 470:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 471:           mad r11.z, r15.x, r12.w, r11.z
 472:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 473:           mad r11.z, r15.y, r12.w, r11.z
 474:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 475:           mad r11.z, r15.z, r12.w, r11.z
 476:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 477:           mad r11.x, r15.w, r12.w, r11.z
 478:         endif 
 479:       endif 
 480:     else 
 481:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 482:     endif 
 483:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 484:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 485:     ge r11.z, l(0.000000), r13.z
 486:     ge r12.w, r13.z, l(1.000000)
 487:     or r11.z, r11.z, r12.w
 488:     movc r11.x, r11.z, l(1.000000), r11.x
 489:   else 
 490:     mov r11.x, l(1.000000)
 491:   endif 
 492:   dp3 r11.z, r2.yzwy, r12.xyzx
 493:   min r10.w, r10.w, l(4.000000)
 494:   add r11.z, -r5.w, r11.z
 495:   mul_sat r11.z, r6.x, r11.z
 496:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 497:   mul r11.z, r11.z, r11.z
 498:   mul r11.z, r11.z, r12.y
 499:   mul r11.z, r1.w, r11.z
 500:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 501:   movc r11.z, r6.y, r12.y, r11.z
 502:   dp2 r13.x, r12.zxzz, r9.xyxx
 503:   dp2 r13.y, r12.zxzz, r9.yzyy
 504:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 505:   mad r11.y, -r11.y, r11.w, cb2[1].y
 506:   lt r11.y, r11.y, l(0.000000)
 507:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 508:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 509:   mul r11.w, r11.y, r11.w
 510:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 511:   mul r11.y, r11.y, r12.x
 512:   lt r11.y, l(0.000000), r11.y
 513:   movc r11.y, r11.y, r3.x, r2.x
 514:   mad r11.w, r7.y, r11.w, l(0.500000)
 515:   ge r12.x, r11.w, -r11.w
 516:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 517:   mul r11.w, r11.w, r12.x
 518:   frc r11.w, r11.w
 519:   mul r11.w, r11.w, r12.x
 520:   ge r11.y, r11.y, r11.w
 521:   and r11.y, r11.y, l(0x3f800000)
 522:   movc r11.y, r6.z, r11.y, r11.z
 523:   add r11.x, r11.x, l(-1.000000)
 524:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 525:   mul r11.x, r11.x, r11.y
 526:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 527:   mul r11.xyz, r10.wwww, r11.xyzx
 528:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 529:   mul r11.xyz, r11.xyzx, r12.xyzx
 530:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 531:   iadd r8.w, r8.w, l(1)
 532: endloop 
 533: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 534: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 535: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 536: max r2.xyz, r2.xyzx, r3.yzwy
 537: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 538: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 539: mov o0.w, r0.w
 540: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 362 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: mul r5.xyz, r4.yyyy, cb3[1].xyzx
  38: mad r5.xyz, cb3[0].xyzx, r4.xxxx, r5.xyzx
  39: mad r5.xyz, cb3[2].xyzx, r4.zzzz, r5.xyzx
  40: add r5.xyz, r5.xyzx, cb3[3].xyzx
  41: lt r4.w, l(0.000000), cb3[27].y
  42: if_nz r4.w
  43:   eq r4.w, cb3[27].y, l(1.000000)
  44:   if_nz r4.w
  45:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  46:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  47:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  48:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  49:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  50:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  51:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  52:   else 
  53:     eq r5.w, cb3[27].y, l(2.000000)
  54:     if_nz r5.w
  55:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  56:       round_ni r6.xy, r6.xyxx
  57:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  58:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  59:       mul r8.xyzw, r7.xxzz, r7.xxzz
  60:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  61:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  62:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  63:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  64:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  65:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  66:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  67:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  68:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  69:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  70:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  71:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  72:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  73:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  74:       mov r10.z, r9.x
  75:       mov r10.w, r6.z
  76:       mov r8.z, r11.x
  77:       mov r8.w, r7.x
  78:       add r12.xyzw, r8.zwxz, r10.zwxz
  79:       mov r9.z, r10.y
  80:       mov r9.w, r6.w
  81:       mov r11.z, r8.y
  82:       mov r11.w, r7.z
  83:       add r7.xyz, r9.zywz, r11.zywz
  84:       div r8.xyz, r8.xzwx, r12.zwyz
  85:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  86:       div r9.xyz, r11.zywz, r7.xyzx
  87:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
  88:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
  89:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
  90:       mov r8.w, r9.x
  91:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
  92:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
  93:       mov r9.w, r8.y
  94:       mov r8.yw, r9.yyyz
  95:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
  96:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
  97:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
  98:       mul r13.xyzw, r7.xxxy, r12.zwyz
  99:       mul r14.xyzw, r7.yyzz, r12.xyzw
 100:       mul r5.w, r7.z, r12.y
 101:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 102:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 103:       mul r6.y, r6.y, r13.y
 104:       mad r6.x, r13.x, r6.x, r6.y
 105:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 106:       mad r6.x, r13.z, r6.y, r6.x
 107:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 108:       mad r6.x, r13.w, r6.y, r6.x
 109:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 110:       mad r6.x, r14.x, r6.y, r6.x
 111:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 112:       mad r6.x, r14.y, r6.y, r6.x
 113:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 114:       mad r6.x, r14.z, r6.y, r6.x
 115:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 116:       mad r6.x, r14.w, r6.y, r6.x
 117:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 118:       mad r4.w, r5.w, r6.y, r6.x
 119:     else 
 120:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 121:       round_ni r6.xy, r6.xyxx
 122:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 123:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 124:       mul r8.xyzw, r7.xxzz, r7.xxzz
 125:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 126:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 127:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 128:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 129:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 130:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 131:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 132:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 133:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 134:       mul r10.z, r7.y, l(0.081632)
 135:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 136:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 137:       mov r10.x, r11.y
 138:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 139:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 140:       mov r8.y, r7.x
 141:       mov r8.w, r9.y
 142:       add r10.xyzw, r8.xyzw, r10.xyzw
 143:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 144:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 145:       mov r9.y, r7.y
 146:       add r7.xyzw, r9.xyzw, r11.xyzw
 147:       div r8.xyzw, r8.xyzw, r10.xyzw
 148:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 149:       div r9.xyzw, r9.xyzw, r7.xyzw
 150:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 151:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 152:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 153:       mov r11.xzw, r8.yyzw
 154:       mov r11.y, r9.x
 155:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 156:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 157:       mov r8.y, r11.y
 158:       mov r11.y, r9.z
 159:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 160:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 161:       mov r8.z, r11.y
 162:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 163:       mov r11.y, r9.w
 164:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 165:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 166:       mov r8.w, r11.y
 167:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 168:       mov r9.xzw, r11.xxzw
 169:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 170:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 171:       mov r9.x, r8.x
 172:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 173:       mul r17.xyzw, r7.xxxx, r10.xyzw
 174:       mul r18.xyzw, r7.yyyy, r10.xyzw
 175:       mul r19.xyzw, r7.zzzz, r10.xyzw
 176:       mul r7.xyzw, r7.wwww, r10.xyzw
 177:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 178:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 179:       mul r8.x, r8.x, r17.y
 180:       mad r5.w, r17.x, r5.w, r8.x
 181:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 182:       mad r5.w, r17.z, r6.z, r5.w
 183:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 184:       mad r5.w, r17.w, r6.z, r5.w
 185:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 186:       mad r5.w, r18.x, r6.z, r5.w
 187:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 188:       mad r5.w, r18.y, r6.z, r5.w
 189:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 190:       mad r5.w, r18.z, r6.z, r5.w
 191:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 192:       mad r5.w, r18.w, r6.z, r5.w
 193:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 194:       mad r5.w, r19.x, r6.z, r5.w
 195:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 196:       mad r5.w, r19.y, r6.z, r5.w
 197:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 198:       mad r5.w, r19.z, r6.z, r5.w
 199:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 200:       mad r5.w, r19.w, r6.z, r5.w
 201:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 202:       mad r5.w, r7.x, r6.z, r5.w
 203:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 204:       mad r5.w, r7.y, r6.z, r5.w
 205:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 206:       mad r5.w, r7.z, r6.z, r5.w
 207:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 208:       mad r4.w, r7.w, r6.x, r5.w
 209:     endif 
 210:   endif 
 211: else 
 212:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 213: endif 
 214: add r5.x, -cb3[27].x, l(1.000000)
 215: mad r4.w, r4.w, cb3[27].x, r5.x
 216: ge r5.x, l(0.000000), r5.z
 217: ge r5.y, r5.z, l(1.000000)
 218: or r5.x, r5.y, r5.x
 219: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 220: min r5.z, cb2[11].z, l(4.000000)
 221: add r5.w, cb4[9].w, -cb4[10].x
 222: add r6.x, cb4[9].w, cb4[10].x
 223: add r6.x, -r5.w, r6.x
 224: add r5.y, -r5.w, r5.y
 225: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 226: mul_sat r5.y, r5.y, r6.x
 227: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 228: mul r5.y, r5.y, r5.y
 229: mul r5.y, r5.y, r6.y
 230: mul r5.y, r1.w, r5.y
 231: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 232: mad r6.w, r5.y, l(0.500000), l(0.500000)
 233: movc r5.y, r6.y, r6.w, r5.y
 234: ne r6.w, cb4[10].y, l(0.000000)
 235: sincos r7.x, r8.x, cb4[10].y
 236: mov r9.x, -r7.x
 237: mov r9.y, r8.x
 238: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 239: mov r9.z, r7.x
 240: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 241: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 242: add r7.z, -cb0[6].y, cb2[1].y
 243: lt r7.z, r7.z, l(0.000000)
 244: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 245: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 246: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 247: mul r7.xw, r7.zzzz, r7.xxxw
 248: lt r7.x, l(0.000000), r7.x
 249: movc r7.x, r7.x, r3.x, r2.x
 250: ge r7.y, cb4[10].z, l(1.000000)
 251: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 252: mad r7.z, r7.y, r7.w, l(0.500000)
 253: ge r7.w, r7.z, -r7.z
 254: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 255: mul r7.z, r7.w, r7.z
 256: frc r7.z, r7.z
 257: mul r7.z, r7.z, r7.w
 258: ge r7.x, r7.x, r7.z
 259: and r7.x, r7.x, l(0x3f800000)
 260: movc r5.y, r6.z, r7.x, r5.y
 261: add r4.w, r4.w, l(-1.000000)
 262: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 263: movc r4.w, r5.x, l(1.000000), r4.w
 264: mul r4.w, r4.w, r5.y
 265: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 266: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 267: mul r5.xyz, r5.zzzz, r8.xyzx
 268: mov_sat r8.xyz, cb0[7].xyzx
 269: min r4.w, cb0[11].x, cb2[11].y
 270: ftoi r4.w, r4.w
 271: mov r10.xyz, l(0,0,0,0)
 272: mov r8.w, l(0)
 273: loop 
 274:   ige r9.w, r8.w, r4.w
 275:   breakc_nz r9.w
 276:   ushr r9.w, r8.w, l(2)
 277:   and r10.w, r8.w, l(3)
 278:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 279:   ftoi r9.w, r9.w
 280:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 281:   dp3 r10.w, r11.xyzx, r11.xyzx
 282:   max r10.w, r10.w, l(0.000061)
 283:   rsq r11.w, r10.w
 284:   mul r12.xyz, r11.wwww, r11.xyzx
 285:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 286:   mul r10.w, r10.w, cb1[r9.w + 512].x
 287:   mad r10.w, -r10.w, r10.w, l(1.000000)
 288:   max r10.w, r10.w, l(0.000000)
 289:   mul r10.w, r10.w, r10.w
 290:   mul r10.w, r10.w, r11.x
 291:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 292:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 293:   mul r11.x, r11.x, r11.x
 294:   mul r10.w, r10.w, r11.x
 295:   ftoi r11.x, cb3[r9.w + 33].w
 296:   ige r11.z, r11.x, l(0)
 297:   if_nz r11.z
 298:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 299:     if_nz r11.z
 300:       round_z r11.z, cb3[r9.w + 33].w
 301:       add r11.z, r11.z, l(1.000000)
 302:       ftoi r11.x, r11.z
 303:     endif 
 304:     ishl r11.x, r11.x, l(2)
 305:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 306:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 307:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 308:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 309:     div r13.xyz, r13.xyzx, r13.wwww
 310:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 311:     if_nz r11.x
 312:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 313:       if_nz r11.x
 314:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 315:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 316:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 317:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 318:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 319:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 320:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 321:       else 
 322:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 323:         if_nz r11.z
 324:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 325:           round_ni r14.xy, r14.xyxx
 326:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 327:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 328:           mul r16.xyzw, r15.xxzz, r15.xxzz
 329:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 330:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 331:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 332:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 333:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 334:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 335:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 336:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 337:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 338:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 339:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 340:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 341:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 342:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 343:           mov r18.z, r17.x
 344:           mov r18.w, r14.z
 345:           mov r16.z, r19.x
 346:           mov r16.w, r15.x
 347:           add r20.xyzw, r16.zwxz, r18.zwxz
 348:           mov r17.z, r18.y
 349:           mov r17.w, r14.w
 350:           mov r19.z, r16.y
 351:           mov r19.w, r15.z
 352:           add r15.xyz, r17.zywz, r19.zywz
 353:           div r16.xyz, r16.xzwx, r20.zwyz
 354:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 355:           div r17.xyz, r19.zywz, r15.xyzx
 356:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 357:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 358:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 359:           mov r16.w, r17.x
 360:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 361:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 362:           mov r17.w, r16.y
 363:           mov r16.yw, r17.yyyz
 364:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 365:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 366:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 367:           mul r21.xyzw, r15.xxxy, r20.zwyz
 368:           mul r22.xyzw, r15.yyzz, r20.xyzw
 369:           mul r11.z, r15.z, r20.y
 370:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 371:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 372:           mul r13.w, r13.w, r21.y
 373:           mad r12.w, r21.x, r12.w, r13.w
 374:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 375:           mad r12.w, r21.z, r13.w, r12.w
 376:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 377:           mad r12.w, r21.w, r13.w, r12.w
 378:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 379:           mad r12.w, r22.x, r13.w, r12.w
 380:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 381:           mad r12.w, r22.y, r13.w, r12.w
 382:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 383:           mad r12.w, r22.z, r13.w, r12.w
 384:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 385:           mad r12.w, r22.w, r13.w, r12.w
 386:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 387:           mad r11.x, r11.z, r13.w, r12.w
 388:         else 
 389:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 390:           round_ni r14.xy, r14.xyxx
 391:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 392:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 393:           mul r16.xyzw, r15.xxzz, r15.xxzz
 394:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 395:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 396:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 397:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 398:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 399:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 400:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 401:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 402:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 403:           mul r18.z, r15.y, l(0.081632)
 404:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 405:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 406:           mov r18.x, r19.y
 407:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 408:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 409:           mov r16.y, r15.x
 410:           mov r16.w, r17.y
 411:           add r18.xyzw, r16.xyzw, r18.xyzw
 412:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 413:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 414:           mov r17.y, r15.y
 415:           add r15.xyzw, r17.xyzw, r19.xyzw
 416:           div r16.xyzw, r16.xyzw, r18.xyzw
 417:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 418:           div r17.xyzw, r17.xyzw, r15.xyzw
 419:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 420:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 421:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 422:           mov r19.xzw, r16.yyzw
 423:           mov r19.y, r17.x
 424:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 425:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 426:           mov r16.y, r19.y
 427:           mov r19.y, r17.z
 428:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 429:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 430:           mov r16.z, r19.y
 431:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 432:           mov r19.y, r17.w
 433:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 434:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 435:           mov r16.w, r19.y
 436:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 437:           mov r17.xzw, r19.xxzw
 438:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 439:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 440:           mov r17.x, r16.x
 441:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 442:           mul r25.xyzw, r15.xxxx, r18.xyzw
 443:           mul r26.xyzw, r15.yyyy, r18.xyzw
 444:           mul r27.xyzw, r15.zzzz, r18.xyzw
 445:           mul r15.xyzw, r15.wwww, r18.xyzw
 446:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 447:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 448:           mul r12.w, r12.w, r25.y
 449:           mad r11.z, r25.x, r11.z, r12.w
 450:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 451:           mad r11.z, r25.z, r12.w, r11.z
 452:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 453:           mad r11.z, r25.w, r12.w, r11.z
 454:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 455:           mad r11.z, r26.x, r12.w, r11.z
 456:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 457:           mad r11.z, r26.y, r12.w, r11.z
 458:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 459:           mad r11.z, r26.z, r12.w, r11.z
 460:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 461:           mad r11.z, r26.w, r12.w, r11.z
 462:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 463:           mad r11.z, r27.x, r12.w, r11.z
 464:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 465:           mad r11.z, r27.y, r12.w, r11.z
 466:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 467:           mad r11.z, r27.z, r12.w, r11.z
 468:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 469:           mad r11.z, r27.w, r12.w, r11.z
 470:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 471:           mad r11.z, r15.x, r12.w, r11.z
 472:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 473:           mad r11.z, r15.y, r12.w, r11.z
 474:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 475:           mad r11.z, r15.z, r12.w, r11.z
 476:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 477:           mad r11.x, r15.w, r12.w, r11.z
 478:         endif 
 479:       endif 
 480:     else 
 481:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 482:     endif 
 483:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 484:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 485:     ge r11.z, l(0.000000), r13.z
 486:     ge r12.w, r13.z, l(1.000000)
 487:     or r11.z, r11.z, r12.w
 488:     movc r11.x, r11.z, l(1.000000), r11.x
 489:   else 
 490:     mov r11.x, l(1.000000)
 491:   endif 
 492:   dp3 r11.z, r2.yzwy, r12.xyzx
 493:   min r10.w, r10.w, l(4.000000)
 494:   add r11.z, -r5.w, r11.z
 495:   mul_sat r11.z, r6.x, r11.z
 496:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 497:   mul r11.z, r11.z, r11.z
 498:   mul r11.z, r11.z, r12.y
 499:   mul r11.z, r1.w, r11.z
 500:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 501:   movc r11.z, r6.y, r12.y, r11.z
 502:   dp2 r13.x, r12.zxzz, r9.xyxx
 503:   dp2 r13.y, r12.zxzz, r9.yzyy
 504:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 505:   mad r11.y, -r11.y, r11.w, cb2[1].y
 506:   lt r11.y, r11.y, l(0.000000)
 507:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 508:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 509:   mul r11.w, r11.y, r11.w
 510:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 511:   mul r11.y, r11.y, r12.x
 512:   lt r11.y, l(0.000000), r11.y
 513:   movc r11.y, r11.y, r3.x, r2.x
 514:   mad r11.w, r7.y, r11.w, l(0.500000)
 515:   ge r12.x, r11.w, -r11.w
 516:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 517:   mul r11.w, r11.w, r12.x
 518:   frc r11.w, r11.w
 519:   mul r11.w, r11.w, r12.x
 520:   ge r11.y, r11.y, r11.w
 521:   and r11.y, r11.y, l(0x3f800000)
 522:   movc r11.y, r6.z, r11.y, r11.z
 523:   add r11.x, r11.x, l(-1.000000)
 524:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 525:   mul r11.x, r11.x, r11.y
 526:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 527:   mul r11.xyz, r10.wwww, r11.xyzx
 528:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 529:   mul r11.xyz, r11.xyzx, r12.xyzx
 530:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 531:   iadd r8.w, r8.w, l(1)
 532: endloop 
 533: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 534: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 535: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 536: max r2.xyz, r2.xyzx, r3.yzwy
 537: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 538: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 539: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 540: mov o0.w, r0.w
 541: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 200 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[8], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb2[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb2[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb2[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb2[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb2[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 237: min r2.z, cb1[11].z, l(4.000000)
 238: add r2.w, cb3[9].w, -cb3[10].x
 239: add r4.z, cb3[9].w, cb3[10].x
 240: add r4.z, -r2.w, r4.z
 241: add r2.y, -r2.w, r2.y
 242: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 243: mul_sat r2.y, r2.w, r2.y
 244: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 245: mul r2.y, r2.y, r2.y
 246: mul r2.y, r2.y, r2.w
 247: mul r1.w, r1.w, r2.y
 248: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 249: mad r4.z, r1.w, l(0.500000), l(0.500000)
 250: movc r1.w, r2.y, r4.z, r1.w
 251: ne r2.y, cb3[10].y, l(0.000000)
 252: sincos r5.x, r6.x, cb3[10].y
 253: mov r7.x, -r5.x
 254: mov r7.y, r6.x
 255: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 256: mov r7.z, r5.x
 257: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 258: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 259: add r2.y, -cb0[6].y, cb1[1].y
 260: lt r2.y, r2.y, l(0.000000)
 261: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 262: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 263: mul r5.x, r2.y, r5.x
 264: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 265: mul r2.y, r2.y, r4.z
 266: lt r2.y, l(0.000000), r2.y
 267: movc r2.x, r2.y, r3.x, r2.x
 268: ge r2.y, cb3[10].z, l(1.000000)
 269: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 270: mad r2.y, r2.y, r5.x, l(0.500000)
 271: ge r3.x, r2.y, -r2.y
 272: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 273: mul r2.y, r2.y, r3.x
 274: frc r2.y, r2.y
 275: mul r2.y, r2.y, r3.x
 276: ge r2.x, r2.x, r2.y
 277: and r2.x, r2.x, l(0x3f800000)
 278: movc r1.w, r2.w, r2.x, r1.w
 279: add r2.x, r4.x, l(-1.000000)
 280: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 281: movc r2.x, r4.y, l(1.000000), r2.x
 282: mul r1.w, r1.w, r2.x
 283: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 284: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 285: mul r2.xyz, r2.zzzz, r2.xywx
 286: mov_sat r4.xyz, cb0[7].xyzx
 287: mul r2.xyz, r2.xyzx, r4.xyzx
 288: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 289: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 290: max r2.xyz, r2.xyzx, r3.yzwy
 291: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 292: mul o0.xyz, r0.xyzx, cb3[12].yzwy
 293: mov o0.w, r0.w
 294: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 201 math, 19 temp registers, 5 textures, 10 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 unity_FogColor at 944
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 2 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 3 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[28], immediateIndexed
      dcl_constantbuffer CB2[29], dynamicIndexed
      dcl_constantbuffer CB3[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 19
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb3[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb3[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb3[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb3[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb3[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb3[8].x
  17:   add r2.x, -cb3[8].x, cb3[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb1[25].w, l(0.000000)
  29: max r4.y, cb1[26].w, l(0.000000)
  30: max r4.z, cb1[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb3[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb3[0].x, cb3[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb2[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb2[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb2[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb2[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb2[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb2[r4.w + 1].xyzx
  55: mad r5.xyz, cb2[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r4.xyz, cb2[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r4.xyz, r4.xyzx, cb2[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb2[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb2[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r5.xyzw, r4.xyxy, cb2[25].xyzw
  63:     sample_c_lz r6.x, r5.xyxx, t4.xxxx, s0, r4.z
  64:     sample_c_lz r6.y, r5.zwzz, t4.xxxx, s0, r4.z
  65:     add r5.xyzw, r4.xyxy, cb2[26].xyzw
  66:     sample_c_lz r6.z, r5.xyxx, t4.xxxx, s0, r4.z
  67:     sample_c_lz r6.w, r5.zwzz, t4.xxxx, s0, r4.z
  68:     dp4 r4.w, r6.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.x, cb2[27].y, l(2.000000)
  71:     if_nz r5.x
  72:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r5.xy, r5.xyxx
  74:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
  75:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r7.xyzw, r6.xxzz, r6.xxzz
  77:       mul r6.xz, r7.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r7.xy, r7.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r5.zwzz
  79:       add r7.zw, -r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r8.xy, r5.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r8.xy, -r8.xyxx, r8.xyxx, r7.zwzz
  82:       max r5.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r5.zw, -r5.zzzw, r5.zzzw, r6.yyyw
  84:       add r8.xy, r8.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r5.zw, r5.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r9.xy, r7.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r7.xy, r7.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r8.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r10.xy, r5.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r5.zw, r6.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r9.z, r8.x
  92:       mov r9.w, r5.z
  93:       mov r7.z, r10.x
  94:       mov r7.w, r6.x
  95:       add r11.xyzw, r7.zwxz, r9.zwxz
  96:       mov r8.z, r9.y
  97:       mov r8.w, r5.w
  98:       mov r10.z, r7.y
  99:       mov r10.w, r6.z
 100:       add r6.xyz, r8.zywz, r10.zywz
 101:       div r7.xyz, r7.xzwx, r11.zwyz
 102:       add r7.xyz, r7.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r8.xyz, r10.zywz, r6.xyzx
 104:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r7.xyz, r7.yxzy, cb2[28].xxxx
 106:       mul r8.xyz, r8.xyzx, cb2[28].yyyy
 107:       mov r7.w, r8.x
 108:       mad r9.xyzw, r5.xyxy, cb2[28].xyxy, r7.ywxw
 109:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r7.zzzw
 110:       mov r8.w, r7.y
 111:       mov r7.yw, r8.yyyz
 112:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyzy
 113:       mad r8.xyzw, r5.xyxy, cb2[28].xyxy, r8.wywz
 114:       mad r7.xyzw, r5.xyxy, cb2[28].xyxy, r7.xwzw
 115:       mul r12.xyzw, r6.xxxy, r11.zwyz
 116:       mul r13.xyzw, r6.yyzz, r11.xyzw
 117:       mul r5.x, r6.z, r11.y
 118:       sample_c_lz r5.y, r9.xyxx, t4.xxxx, s0, r4.z
 119:       sample_c_lz r6.x, r9.zwzz, t4.xxxx, s0, r4.z
 120:       mul r6.x, r6.x, r12.y
 121:       mad r5.y, r12.x, r5.y, r6.x
 122:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 123:       mad r5.y, r12.z, r5.z, r5.y
 124:       sample_c_lz r5.z, r8.xyxx, t4.xxxx, s0, r4.z
 125:       mad r5.y, r12.w, r5.z, r5.y
 126:       sample_c_lz r5.z, r10.xyxx, t4.xxxx, s0, r4.z
 127:       mad r5.y, r13.x, r5.z, r5.y
 128:       sample_c_lz r5.z, r10.zwzz, t4.xxxx, s0, r4.z
 129:       mad r5.y, r13.y, r5.z, r5.y
 130:       sample_c_lz r5.z, r8.zwzz, t4.xxxx, s0, r4.z
 131:       mad r5.y, r13.z, r5.z, r5.y
 132:       sample_c_lz r5.z, r7.xyxx, t4.xxxx, s0, r4.z
 133:       mad r5.y, r13.w, r5.z, r5.y
 134:       sample_c_lz r5.z, r7.zwzz, t4.xxxx, s0, r4.z
 135:       mad r4.w, r5.x, r5.z, r5.y
 136:     else 
 137:       mad r5.xy, r4.xyxx, cb2[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r5.xy, r5.xyxx
 139:       mad r5.zw, r4.xxxy, cb2[28].zzzw, -r5.xxxy
 140:       add r6.xyzw, r5.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r7.xyzw, r6.xxzz, r6.xxzz
 142:       mul r8.yw, r7.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r6.xz, r7.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r5.zzwz
 144:       add r7.xy, -r5.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r7.xy, -r7.zwzz, r7.zwzz, r7.xyxx
 147:       max r7.zw, r5.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r6.yw, -r7.zzzw, r7.zzzw, r6.yyyw
 149:       add r7.xy, r7.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r6.yw, r6.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r9.z, r6.y, l(0.081632)
 152:       mul r10.xyz, r6.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r6.xy, r7.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r9.x, r10.y
 155:       mad r9.yw, r5.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r7.xz, r5.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r7.y, r6.x
 158:       mov r7.w, r8.y
 159:       add r9.xyzw, r7.xyzw, r9.xyzw
 160:       mad r10.yw, r5.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r8.xz, r5.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r8.y, r6.y
 163:       add r6.xyzw, r8.xyzw, r10.xyzw
 164:       div r7.xyzw, r7.xyzw, r9.xyzw
 165:       add r7.xyzw, r7.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r8.xyzw, r8.xyzw, r6.xyzw
 167:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r7.xyzw, r7.wxyz, cb2[28].xxxx
 169:       mul r8.xyzw, r8.xwyz, cb2[28].yyyy
 170:       mov r10.xzw, r7.yyzw
 171:       mov r10.y, r8.x
 172:       mad r11.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 173:       mad r5.zw, r5.xxxy, cb2[28].xxxy, r10.wwwy
 174:       mov r7.y, r10.y
 175:       mov r10.y, r8.z
 176:       mad r12.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 177:       mad r13.xy, r5.xyxx, cb2[28].xyxx, r10.wyww
 178:       mov r7.z, r10.y
 179:       mad r14.xyzw, r5.xyxy, cb2[28].xyxy, r7.xyxz
 180:       mov r10.y, r8.w
 181:       mad r15.xyzw, r5.xyxy, cb2[28].xyxy, r10.xyzy
 182:       mad r7.yz, r5.xxyx, cb2[28].xxyx, r10.wwyw
 183:       mov r7.w, r10.y
 184:       mad r13.zw, r5.xxxy, cb2[28].xxxy, r7.xxxw
 185:       mov r8.xzw, r10.xxzw
 186:       mad r10.xyzw, r5.xyxy, cb2[28].xyxy, r8.xyzy
 187:       mad r8.zw, r5.xxxy, cb2[28].xxxy, r8.wwwy
 188:       mov r8.x, r7.x
 189:       mad r5.xy, r5.xyxx, cb2[28].xyxx, r8.xyxx
 190:       mul r16.xyzw, r6.xxxx, r9.xyzw
 191:       mul r17.xyzw, r6.yyyy, r9.xyzw
 192:       mul r18.xyzw, r6.zzzz, r9.xyzw
 193:       mul r6.xyzw, r6.wwww, r9.xyzw
 194:       sample_c_lz r7.x, r11.xyxx, t4.xxxx, s0, r4.z
 195:       sample_c_lz r7.w, r11.zwzz, t4.xxxx, s0, r4.z
 196:       mul r7.w, r7.w, r16.y
 197:       mad r7.x, r16.x, r7.x, r7.w
 198:       sample_c_lz r5.z, r5.zwzz, t4.xxxx, s0, r4.z
 199:       mad r5.z, r16.z, r5.z, r7.x
 200:       sample_c_lz r5.w, r14.xyxx, t4.xxxx, s0, r4.z
 201:       mad r5.z, r16.w, r5.w, r5.z
 202:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r4.z
 203:       mad r5.z, r17.x, r5.w, r5.z
 204:       sample_c_lz r5.w, r12.zwzz, t4.xxxx, s0, r4.z
 205:       mad r5.z, r17.y, r5.w, r5.z
 206:       sample_c_lz r5.w, r13.xyxx, t4.xxxx, s0, r4.z
 207:       mad r5.z, r17.z, r5.w, r5.z
 208:       sample_c_lz r5.w, r14.zwzz, t4.xxxx, s0, r4.z
 209:       mad r5.z, r17.w, r5.w, r5.z
 210:       sample_c_lz r5.w, r15.xyxx, t4.xxxx, s0, r4.z
 211:       mad r5.z, r18.x, r5.w, r5.z
 212:       sample_c_lz r5.w, r15.zwzz, t4.xxxx, s0, r4.z
 213:       mad r5.z, r18.y, r5.w, r5.z
 214:       sample_c_lz r5.w, r7.yzyy, t4.xxxx, s0, r4.z
 215:       mad r5.z, r18.z, r5.w, r5.z
 216:       sample_c_lz r5.w, r13.zwzz, t4.xxxx, s0, r4.z
 217:       mad r5.z, r18.w, r5.w, r5.z
 218:       sample_c_lz r5.w, r10.xyxx, t4.xxxx, s0, r4.z
 219:       mad r5.z, r6.x, r5.w, r5.z
 220:       sample_c_lz r5.w, r10.zwzz, t4.xxxx, s0, r4.z
 221:       mad r5.z, r6.y, r5.w, r5.z
 222:       sample_c_lz r5.w, r8.zwzz, t4.xxxx, s0, r4.z
 223:       mad r5.z, r6.z, r5.w, r5.z
 224:       sample_c_lz r5.x, r5.xyxx, t4.xxxx, s0, r4.z
 225:       mad r4.w, r6.w, r5.x, r5.z
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r4.xyxx, t4.xxxx, s0, r4.z
 230: endif 
 231: add r4.x, -cb2[27].x, l(1.000000)
 232: mad r4.x, r4.w, cb2[27].x, r4.x
 233: ge r4.y, l(0.000000), r4.z
 234: ge r4.z, r4.z, l(1.000000)
 235: or r4.y, r4.z, r4.y
 236: dp3 r2.y, r2.yzwy, cb0[6].xyzx
 237: min r2.z, cb1[11].z, l(4.000000)
 238: add r2.w, cb3[9].w, -cb3[10].x
 239: add r4.z, cb3[9].w, cb3[10].x
 240: add r4.z, -r2.w, r4.z
 241: add r2.y, -r2.w, r2.y
 242: div r2.w, l(1.000000, 1.000000, 1.000000, 1.000000), r4.z
 243: mul_sat r2.y, r2.w, r2.y
 244: mad r2.w, r2.y, l(-2.000000), l(3.000000)
 245: mul r2.y, r2.y, r2.y
 246: mul r2.y, r2.y, r2.w
 247: mul r1.w, r1.w, r2.y
 248: ne r2.yw, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[0].xxxy
 249: mad r4.z, r1.w, l(0.500000), l(0.500000)
 250: movc r1.w, r2.y, r4.z, r1.w
 251: ne r2.y, cb3[10].y, l(0.000000)
 252: sincos r5.x, r6.x, cb3[10].y
 253: mov r7.x, -r5.x
 254: mov r7.y, r6.x
 255: dp2 r6.x, cb0[6].zxzz, r7.xyxx
 256: mov r7.z, r5.x
 257: dp2 r6.y, cb0[6].zxzz, r7.yzyy
 258: movc r4.zw, r2.yyyy, r6.xxxy, cb0[6].xxxz
 259: add r2.y, -cb0[6].y, cb1[1].y
 260: lt r2.y, r2.y, l(0.000000)
 261: movc r2.y, r2.y, l(1.000000), l(-1.000000)
 262: dp2 r5.x, cb1[2].xzxx, r4.zwzz
 263: mul r5.x, r2.y, r5.x
 264: dp2 r4.z, cb1[0].xzxx, r4.zwzz
 265: mul r2.y, r2.y, r4.z
 266: lt r2.y, l(0.000000), r2.y
 267: movc r2.x, r2.y, r3.x, r2.x
 268: ge r2.y, cb3[10].z, l(1.000000)
 269: movc r2.y, r2.y, l(0.500000), l(-0.500000)
 270: mad r2.y, r2.y, r5.x, l(0.500000)
 271: ge r3.x, r2.y, -r2.y
 272: movc r3.x, r3.x, l(1.000000), l(-1.000000)
 273: mul r2.y, r2.y, r3.x
 274: frc r2.y, r2.y
 275: mul r2.y, r2.y, r3.x
 276: ge r2.x, r2.x, r2.y
 277: and r2.x, r2.x, l(0x3f800000)
 278: movc r1.w, r2.w, r2.x, r1.w
 279: add r2.x, r4.x, l(-1.000000)
 280: mad r2.x, cb3[10].w, r2.x, l(1.000000)
 281: movc r2.x, r4.y, l(1.000000), r2.x
 282: mul r1.w, r1.w, r2.x
 283: add r2.xyw, -cb3[11].yzyw, l(1.000000, 1.000000, 0.000000, 1.000000)
 284: mad r2.xyw, r1.wwww, r2.xyxw, cb3[11].yzyw
 285: mul r2.xyz, r2.zzzz, r2.xywx
 286: mov_sat r4.xyz, cb0[7].xyzx
 287: mul r2.xyz, r2.xyzx, r4.xyzx
 288: mad r4.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 289: mad r1.xyz, cb3[4].wwww, r4.xyzx, r1.xyzx
 290: max r2.xyz, r2.xyzx, r3.yzwy
 291: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 292: mad r0.xyz, r0.xyzx, cb3[12].yzwy, -cb0[59].xyzx
 293: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 294: mov o0.w, r0.w
 295: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 376 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyz 
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[12], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyz
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r5.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r5.xyz, r5.xyzx, cb3[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb3[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb3[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  63:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  64:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  65:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  66:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  67:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  68:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.w, cb3[27].y, l(2.000000)
  71:     if_nz r5.w
  72:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r6.xy, r6.xyxx
  74:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  75:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r8.xyzw, r7.xxzz, r7.xxzz
  77:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  79:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  82:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  84:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r10.z, r9.x
  92:       mov r10.w, r6.z
  93:       mov r8.z, r11.x
  94:       mov r8.w, r7.x
  95:       add r12.xyzw, r8.zwxz, r10.zwxz
  96:       mov r9.z, r10.y
  97:       mov r9.w, r6.w
  98:       mov r11.z, r8.y
  99:       mov r11.w, r7.z
 100:       add r7.xyz, r9.zywz, r11.zywz
 101:       div r8.xyz, r8.xzwx, r12.zwyz
 102:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r9.xyz, r11.zywz, r7.xyzx
 104:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
 106:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
 107:       mov r8.w, r9.x
 108:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
 109:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
 110:       mov r9.w, r8.y
 111:       mov r8.yw, r9.yyyz
 112:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
 113:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
 114:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
 115:       mul r13.xyzw, r7.xxxy, r12.zwyz
 116:       mul r14.xyzw, r7.yyzz, r12.xyzw
 117:       mul r5.w, r7.z, r12.y
 118:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 119:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 120:       mul r6.y, r6.y, r13.y
 121:       mad r6.x, r13.x, r6.x, r6.y
 122:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 123:       mad r6.x, r13.z, r6.y, r6.x
 124:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 125:       mad r6.x, r13.w, r6.y, r6.x
 126:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 127:       mad r6.x, r14.x, r6.y, r6.x
 128:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 129:       mad r6.x, r14.y, r6.y, r6.x
 130:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 131:       mad r6.x, r14.z, r6.y, r6.x
 132:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 133:       mad r6.x, r14.w, r6.y, r6.x
 134:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 135:       mad r4.w, r5.w, r6.y, r6.x
 136:     else 
 137:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r6.xy, r6.xyxx
 139:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 140:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r8.xyzw, r7.xxzz, r7.xxzz
 142:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 144:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 147:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 149:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r10.z, r7.y, l(0.081632)
 152:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r10.x, r11.y
 155:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r8.y, r7.x
 158:       mov r8.w, r9.y
 159:       add r10.xyzw, r8.xyzw, r10.xyzw
 160:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r9.y, r7.y
 163:       add r7.xyzw, r9.xyzw, r11.xyzw
 164:       div r8.xyzw, r8.xyzw, r10.xyzw
 165:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r9.xyzw, r9.xyzw, r7.xyzw
 167:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 169:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 170:       mov r11.xzw, r8.yyzw
 171:       mov r11.y, r9.x
 172:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 173:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 174:       mov r8.y, r11.y
 175:       mov r11.y, r9.z
 176:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 177:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 178:       mov r8.z, r11.y
 179:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 180:       mov r11.y, r9.w
 181:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 182:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 183:       mov r8.w, r11.y
 184:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 185:       mov r9.xzw, r11.xxzw
 186:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 187:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 188:       mov r9.x, r8.x
 189:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 190:       mul r17.xyzw, r7.xxxx, r10.xyzw
 191:       mul r18.xyzw, r7.yyyy, r10.xyzw
 192:       mul r19.xyzw, r7.zzzz, r10.xyzw
 193:       mul r7.xyzw, r7.wwww, r10.xyzw
 194:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 195:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 196:       mul r8.x, r8.x, r17.y
 197:       mad r5.w, r17.x, r5.w, r8.x
 198:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 199:       mad r5.w, r17.z, r6.z, r5.w
 200:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 201:       mad r5.w, r17.w, r6.z, r5.w
 202:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 203:       mad r5.w, r18.x, r6.z, r5.w
 204:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 205:       mad r5.w, r18.y, r6.z, r5.w
 206:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 207:       mad r5.w, r18.z, r6.z, r5.w
 208:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 209:       mad r5.w, r18.w, r6.z, r5.w
 210:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 211:       mad r5.w, r19.x, r6.z, r5.w
 212:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 213:       mad r5.w, r19.y, r6.z, r5.w
 214:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 215:       mad r5.w, r19.z, r6.z, r5.w
 216:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 217:       mad r5.w, r19.w, r6.z, r5.w
 218:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 219:       mad r5.w, r7.x, r6.z, r5.w
 220:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 221:       mad r5.w, r7.y, r6.z, r5.w
 222:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 223:       mad r5.w, r7.z, r6.z, r5.w
 224:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 225:       mad r4.w, r7.w, r6.x, r5.w
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 230: endif 
 231: add r5.x, -cb3[27].x, l(1.000000)
 232: mad r4.w, r4.w, cb3[27].x, r5.x
 233: ge r5.x, l(0.000000), r5.z
 234: ge r5.y, r5.z, l(1.000000)
 235: or r5.x, r5.y, r5.x
 236: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 237: min r5.z, cb2[11].z, l(4.000000)
 238: add r5.w, cb4[9].w, -cb4[10].x
 239: add r6.x, cb4[9].w, cb4[10].x
 240: add r6.x, -r5.w, r6.x
 241: add r5.y, -r5.w, r5.y
 242: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 243: mul_sat r5.y, r5.y, r6.x
 244: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 245: mul r5.y, r5.y, r5.y
 246: mul r5.y, r5.y, r6.y
 247: mul r5.y, r1.w, r5.y
 248: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 249: mad r6.w, r5.y, l(0.500000), l(0.500000)
 250: movc r5.y, r6.y, r6.w, r5.y
 251: ne r6.w, cb4[10].y, l(0.000000)
 252: sincos r7.x, r8.x, cb4[10].y
 253: mov r9.x, -r7.x
 254: mov r9.y, r8.x
 255: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 256: mov r9.z, r7.x
 257: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 258: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 259: add r7.z, -cb0[6].y, cb2[1].y
 260: lt r7.z, r7.z, l(0.000000)
 261: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 262: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 263: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 264: mul r7.xw, r7.zzzz, r7.xxxw
 265: lt r7.x, l(0.000000), r7.x
 266: movc r7.x, r7.x, r3.x, r2.x
 267: ge r7.y, cb4[10].z, l(1.000000)
 268: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 269: mad r7.z, r7.y, r7.w, l(0.500000)
 270: ge r7.w, r7.z, -r7.z
 271: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 272: mul r7.z, r7.w, r7.z
 273: frc r7.z, r7.z
 274: mul r7.z, r7.z, r7.w
 275: ge r7.x, r7.x, r7.z
 276: and r7.x, r7.x, l(0x3f800000)
 277: movc r5.y, r6.z, r7.x, r5.y
 278: add r4.w, r4.w, l(-1.000000)
 279: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 280: movc r4.w, r5.x, l(1.000000), r4.w
 281: mul r4.w, r4.w, r5.y
 282: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 283: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 284: mul r5.xyz, r5.zzzz, r8.xyzx
 285: mov_sat r8.xyz, cb0[7].xyzx
 286: min r4.w, cb0[11].x, cb2[11].y
 287: ftoi r4.w, r4.w
 288: mov r10.xyz, l(0,0,0,0)
 289: mov r8.w, l(0)
 290: loop 
 291:   ige r9.w, r8.w, r4.w
 292:   breakc_nz r9.w
 293:   ushr r9.w, r8.w, l(2)
 294:   and r10.w, r8.w, l(3)
 295:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 296:   ftoi r9.w, r9.w
 297:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 298:   dp3 r10.w, r11.xyzx, r11.xyzx
 299:   max r10.w, r10.w, l(0.000061)
 300:   rsq r11.w, r10.w
 301:   mul r12.xyz, r11.wwww, r11.xyzx
 302:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 303:   mul r10.w, r10.w, cb1[r9.w + 512].x
 304:   mad r10.w, -r10.w, r10.w, l(1.000000)
 305:   max r10.w, r10.w, l(0.000000)
 306:   mul r10.w, r10.w, r10.w
 307:   mul r10.w, r10.w, r11.x
 308:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 309:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 310:   mul r11.x, r11.x, r11.x
 311:   mul r10.w, r10.w, r11.x
 312:   ftoi r11.x, cb3[r9.w + 33].w
 313:   ige r11.z, r11.x, l(0)
 314:   if_nz r11.z
 315:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 316:     if_nz r11.z
 317:       round_z r11.z, cb3[r9.w + 33].w
 318:       add r11.z, r11.z, l(1.000000)
 319:       ftoi r11.x, r11.z
 320:     endif 
 321:     ishl r11.x, r11.x, l(2)
 322:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 323:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 324:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 325:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 326:     div r13.xyz, r13.xyzx, r13.wwww
 327:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 328:     if_nz r11.x
 329:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 330:       if_nz r11.x
 331:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 332:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 333:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 334:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 335:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 336:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 337:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 338:       else 
 339:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 340:         if_nz r11.z
 341:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 342:           round_ni r14.xy, r14.xyxx
 343:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 344:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 345:           mul r16.xyzw, r15.xxzz, r15.xxzz
 346:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 347:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 348:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 349:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 350:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 351:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 352:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 353:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 354:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 355:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 356:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 357:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 358:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 359:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 360:           mov r18.z, r17.x
 361:           mov r18.w, r14.z
 362:           mov r16.z, r19.x
 363:           mov r16.w, r15.x
 364:           add r20.xyzw, r16.zwxz, r18.zwxz
 365:           mov r17.z, r18.y
 366:           mov r17.w, r14.w
 367:           mov r19.z, r16.y
 368:           mov r19.w, r15.z
 369:           add r15.xyz, r17.zywz, r19.zywz
 370:           div r16.xyz, r16.xzwx, r20.zwyz
 371:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 372:           div r17.xyz, r19.zywz, r15.xyzx
 373:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 374:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 375:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 376:           mov r16.w, r17.x
 377:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 378:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 379:           mov r17.w, r16.y
 380:           mov r16.yw, r17.yyyz
 381:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 382:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 383:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 384:           mul r21.xyzw, r15.xxxy, r20.zwyz
 385:           mul r22.xyzw, r15.yyzz, r20.xyzw
 386:           mul r11.z, r15.z, r20.y
 387:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 388:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 389:           mul r13.w, r13.w, r21.y
 390:           mad r12.w, r21.x, r12.w, r13.w
 391:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 392:           mad r12.w, r21.z, r13.w, r12.w
 393:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 394:           mad r12.w, r21.w, r13.w, r12.w
 395:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 396:           mad r12.w, r22.x, r13.w, r12.w
 397:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 398:           mad r12.w, r22.y, r13.w, r12.w
 399:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 400:           mad r12.w, r22.z, r13.w, r12.w
 401:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 402:           mad r12.w, r22.w, r13.w, r12.w
 403:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 404:           mad r11.x, r11.z, r13.w, r12.w
 405:         else 
 406:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 407:           round_ni r14.xy, r14.xyxx
 408:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 409:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 410:           mul r16.xyzw, r15.xxzz, r15.xxzz
 411:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 412:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 413:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 414:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 415:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 416:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 417:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 418:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 419:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 420:           mul r18.z, r15.y, l(0.081632)
 421:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 422:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 423:           mov r18.x, r19.y
 424:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 425:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 426:           mov r16.y, r15.x
 427:           mov r16.w, r17.y
 428:           add r18.xyzw, r16.xyzw, r18.xyzw
 429:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 430:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 431:           mov r17.y, r15.y
 432:           add r15.xyzw, r17.xyzw, r19.xyzw
 433:           div r16.xyzw, r16.xyzw, r18.xyzw
 434:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 435:           div r17.xyzw, r17.xyzw, r15.xyzw
 436:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 437:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 438:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 439:           mov r19.xzw, r16.yyzw
 440:           mov r19.y, r17.x
 441:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 442:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 443:           mov r16.y, r19.y
 444:           mov r19.y, r17.z
 445:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 446:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 447:           mov r16.z, r19.y
 448:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 449:           mov r19.y, r17.w
 450:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 451:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 452:           mov r16.w, r19.y
 453:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 454:           mov r17.xzw, r19.xxzw
 455:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 456:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 457:           mov r17.x, r16.x
 458:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 459:           mul r25.xyzw, r15.xxxx, r18.xyzw
 460:           mul r26.xyzw, r15.yyyy, r18.xyzw
 461:           mul r27.xyzw, r15.zzzz, r18.xyzw
 462:           mul r15.xyzw, r15.wwww, r18.xyzw
 463:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 464:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 465:           mul r12.w, r12.w, r25.y
 466:           mad r11.z, r25.x, r11.z, r12.w
 467:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 468:           mad r11.z, r25.z, r12.w, r11.z
 469:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 470:           mad r11.z, r25.w, r12.w, r11.z
 471:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 472:           mad r11.z, r26.x, r12.w, r11.z
 473:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 474:           mad r11.z, r26.y, r12.w, r11.z
 475:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 476:           mad r11.z, r26.z, r12.w, r11.z
 477:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 478:           mad r11.z, r26.w, r12.w, r11.z
 479:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 480:           mad r11.z, r27.x, r12.w, r11.z
 481:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 482:           mad r11.z, r27.y, r12.w, r11.z
 483:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 484:           mad r11.z, r27.z, r12.w, r11.z
 485:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 486:           mad r11.z, r27.w, r12.w, r11.z
 487:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 488:           mad r11.z, r15.x, r12.w, r11.z
 489:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 490:           mad r11.z, r15.y, r12.w, r11.z
 491:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 492:           mad r11.z, r15.z, r12.w, r11.z
 493:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 494:           mad r11.x, r15.w, r12.w, r11.z
 495:         endif 
 496:       endif 
 497:     else 
 498:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 499:     endif 
 500:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 501:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 502:     ge r11.z, l(0.000000), r13.z
 503:     ge r12.w, r13.z, l(1.000000)
 504:     or r11.z, r11.z, r12.w
 505:     movc r11.x, r11.z, l(1.000000), r11.x
 506:   else 
 507:     mov r11.x, l(1.000000)
 508:   endif 
 509:   dp3 r11.z, r2.yzwy, r12.xyzx
 510:   min r10.w, r10.w, l(4.000000)
 511:   add r11.z, -r5.w, r11.z
 512:   mul_sat r11.z, r6.x, r11.z
 513:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 514:   mul r11.z, r11.z, r11.z
 515:   mul r11.z, r11.z, r12.y
 516:   mul r11.z, r1.w, r11.z
 517:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 518:   movc r11.z, r6.y, r12.y, r11.z
 519:   dp2 r13.x, r12.zxzz, r9.xyxx
 520:   dp2 r13.y, r12.zxzz, r9.yzyy
 521:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 522:   mad r11.y, -r11.y, r11.w, cb2[1].y
 523:   lt r11.y, r11.y, l(0.000000)
 524:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 525:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 526:   mul r11.w, r11.y, r11.w
 527:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 528:   mul r11.y, r11.y, r12.x
 529:   lt r11.y, l(0.000000), r11.y
 530:   movc r11.y, r11.y, r3.x, r2.x
 531:   mad r11.w, r7.y, r11.w, l(0.500000)
 532:   ge r12.x, r11.w, -r11.w
 533:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 534:   mul r11.w, r11.w, r12.x
 535:   frc r11.w, r11.w
 536:   mul r11.w, r11.w, r12.x
 537:   ge r11.y, r11.y, r11.w
 538:   and r11.y, r11.y, l(0x3f800000)
 539:   movc r11.y, r6.z, r11.y, r11.z
 540:   add r11.x, r11.x, l(-1.000000)
 541:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 542:   mul r11.x, r11.x, r11.y
 543:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 544:   mul r11.xyz, r10.wwww, r11.xyzx
 545:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 546:   mul r11.xyz, r11.xyzx, r12.xyzx
 547:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 548:   iadd r8.w, r8.w, l(1)
 549: endloop 
 550: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 551: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 552: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 553: max r2.xyz, r2.xyzx, r3.yzwy
 554: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 555: mul o0.xyz, r0.xyzx, cb4[12].yzwy
 556: mov o0.w, r0.w
 557: ret 
// Approximately 0 instruction slots used


//////////////////////////////////////////////////////
Keywords: FOG_LINEAR _ADDITIONAL_LIGHTS _ADDITIONAL_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE _SHADOWS_SOFT
-- Vertex shader for "d3d11":
// No shader variant for this keyword set. The closest match will be used instead.

-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
// Stats: 377 math, 28 temp registers, 5 textures, 20 branches
Set 2D Texture "_BaseMap" to slot 0 sampler slot 1
Set 2D Texture "_EmissionMap" to slot 1 sampler slot 2
Set 2D Texture "_OcclusionMap" to slot 2 sampler slot 3
Set 2D Texture "_FaceShadowMap" to slot 3 sampler slot 4
Set 2D Texture "_MainLightShadowmapTexture" to slot 4 sampler slot -1
Set 2D Texture "_AdditionalLightsShadowmapTexture" to slot 5 sampler slot -1

Set Sampler LinearClampCompare to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Vector4 _MainLightPosition at 96
  Vector4 _MainLightColor at 112
  Vector4 _AdditionalLightsCount at 176
  Vector4 unity_FogColor at 944
}
Constant Buffer "AdditionalLights" (24576 bytes) on slot 1 {
  Vector4 _AdditionalLightsPosition[256] at 0
  Vector4 _AdditionalLightsColor[256] at 4096
  Vector4 _AdditionalLightsAttenuation[256] at 8192
  Vector4 _AdditionalLightsSpotDir[256] at 12288
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 2 {
  Matrix4x4 unity_ObjectToWorld at 0
  Vector4 unity_LightData at 176
  Vector4 unity_LightIndices[2] at 192
  Vector4 unity_SHAr at 400
  Vector4 unity_SHAg at 416
  Vector4 unity_SHAb at 432
}
Constant Buffer "LightShadows" (21008 bytes) on slot 3 {
  Matrix4x4 _MainLightWorldToShadow[5] at 0
  Matrix4x4 _AdditionalLightsWorldToShadow[256] at 4624
  Vector4 _CascadeShadowSplitSpheres0 at 320
  Vector4 _CascadeShadowSplitSpheres1 at 336
  Vector4 _CascadeShadowSplitSpheres2 at 352
  Vector4 _CascadeShadowSplitSpheres3 at 368
  Vector4 _CascadeShadowSplitSphereRadii at 384
  Vector4 _MainLightShadowOffset0 at 400
  Vector4 _MainLightShadowOffset1 at 416
  Vector4 _MainLightShadowParams at 432
  Vector4 _MainLightShadowmapSize at 448
  Vector4 _AdditionalShadowOffset0 at 464
  Vector4 _AdditionalShadowOffset1 at 480
  Vector4 _AdditionalShadowmapSize at 512
  Vector4 _AdditionalShadowParams[256] at 528
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 4 {
  Float _IsFace at 0
  Float _UseFaceShadowMap at 4
  Vector4 _BaseColor at 32
  Float _UseEmission at 52
  Vector3 _EmissionColor at 64
  Float _EmissionMulByBaseColor at 76
  Vector3 _EmissionMapChannelMask at 80
  Float _UseOcclusion at 92
  Float _OcclusionStrength at 96
  Vector4 _OcclusionMapChannelMask at 112
  Float _OcclusionRemapStart at 128
  Float _OcclusionRemapEnd at 132
  Vector3 _IndirectLightMinColor at 144
  Float _CelShadeMidPoint at 156
  Float _CelShadeSoftness at 160
  Float _FaceDirectionOffset at 164
  Float _FlipFaceDirection at 168
  Float _ReceiveShadowMappingAmount at 172
  Float _ReceiveShadowMappingPosOffset at 176
  Vector3 _ShadowMapColor at 180
  Vector3 _OutlineColor at 196
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// SV_TARGET                0   xyzw        0   TARGET   float   xyzw
//
      ps_4_0
      dcl_immediateConstantBuffer { { 1.000000, 0, 0, 0},
                              { 0, 1.000000, 0, 0},
                              { 0, 0, 1.000000, 0},
                              { 0, 0, 0, 1.000000} }
      dcl_constantbuffer CB0[60], immediateIndexed
      dcl_constantbuffer CB1[1024], dynamicIndexed
      dcl_constantbuffer CB2[28], dynamicIndexed
      dcl_constantbuffer CB3[1313], dynamicIndexed
      dcl_constantbuffer CB4[13], immediateIndexed
      dcl_sampler s0, mode_comparison
      dcl_sampler s1, mode_default
      dcl_sampler s2, mode_default
      dcl_sampler s3, mode_default
      dcl_sampler s4, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_resource_texture2d (float,float,float,float) t1
      dcl_resource_texture2d (float,float,float,float) t2
      dcl_resource_texture2d (float,float,float,float) t3
      dcl_resource_texture2d (float,float,float,float) t4
      dcl_resource_texture2d (float,float,float,float) t5
      dcl_input_ps linear v0.xy
      dcl_input_ps linear v1.xyzw
      dcl_input_ps linear v2.xyz
      dcl_output o0.xyzw
      dcl_temps 28
   0: sample r0.xyzw, v0.xyxx, t0.xyzw, s1
   1: mul r0.xyzw, r0.xyzw, cb4[2].xyzw
   2: ne r1.x, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[3].y
   3: if_nz r1.x
   4:   sample r1.xyzw, v0.xyxx, t1.xyzw, s2
   5:   mul r1.xyz, r1.xyzx, cb4[5].xyzx
   6:   mul r1.xyz, r1.xyzx, cb4[4].xyzx
   7: else 
   8:   mov r1.xyz, l(0,0,0,0)
   9: endif 
  10: ne r1.w, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[5].w
  11: if_nz r1.w
  12:   sample r2.xyzw, v0.xyxx, t2.xyzw, s3
  13:   dp4 r1.w, r2.xyzw, cb4[7].xyzw
  14:   add r1.w, r1.w, l(-1.000000)
  15:   mad r1.w, cb4[6].x, r1.w, l(1.000000)
  16:   add r1.w, r1.w, -cb4[8].x
  17:   add r2.x, -cb4[8].x, cb4[8].y
  18:   div_sat r1.w, r1.w, r2.x
  19: else 
  20:   mov r1.w, l(1.000000)
  21: endif 
  22: sample r2.xyzw, v0.xyxx, t3.xyzw, s4
  23: mad r2.yz, v0.xxyx, l(0.000000, -1.000000, 1.000000, 0.000000), l(0.000000, 1.000000, 0.000000, 0.000000)
  24: sample r3.xyzw, r2.yzyy, t3.xyzw, s4
  25: dp3 r2.y, v2.xyzx, v2.xyzx
  26: rsq r2.y, r2.y
  27: mul r2.yzw, r2.yyyy, v2.xxyz
  28: max r4.x, cb2[25].w, l(0.000000)
  29: max r4.y, cb2[26].w, l(0.000000)
  30: max r4.z, cb2[27].w, l(0.000000)
  31: max r3.yzw, r4.xxyz, cb4[9].xxyz
  32: add r4.x, r1.w, l(-1.000000)
  33: mad r4.x, r4.x, l(0.500000), l(1.000000)
  34: mul r3.yzw, r3.yyzw, r4.xxxx
  35: add r4.x, cb4[0].x, cb4[11].x
  36: mad r4.xyz, cb0[6].xyzx, r4.xxxx, v1.xyzx
  37: add r5.xyz, r4.xyzx, -cb3[20].xyzx
  38: add r6.xyz, r4.xyzx, -cb3[21].xyzx
  39: add r7.xyz, r4.xyzx, -cb3[22].xyzx
  40: add r8.xyz, r4.xyzx, -cb3[23].xyzx
  41: dp3 r5.x, r5.xyzx, r5.xyzx
  42: dp3 r5.y, r6.xyzx, r6.xyzx
  43: dp3 r5.z, r7.xyzx, r7.xyzx
  44: dp3 r5.w, r8.xyzx, r8.xyzx
  45: lt r5.xyzw, r5.xyzw, cb3[24].xyzw
  46: and r6.xyzw, r5.xyzw, l(0x3f800000, 0x3f800000, 0x3f800000, 0x3f800000)
  47: movc r5.xyz, r5.xyzx, l(-1.000000,-1.000000,-1.000000,0), l(-0.000000,-0.000000,-0.000000,0)
  48: add r5.xyz, r5.xyzx, r6.yzwy
  49: max r6.yzw, r5.xxyz, l(0.000000, 0.000000, 0.000000, 0.000000)
  50: dp4 r4.w, r6.xyzw, l(4.000000, 3.000000, 2.000000, 1.000000)
  51: add r4.w, -r4.w, l(4.000000)
  52: ftou r4.w, r4.w
  53: ishl r4.w, r4.w, l(2)
  54: mul r5.xyz, r4.yyyy, cb3[r4.w + 1].xyzx
  55: mad r5.xyz, cb3[r4.w + 0].xyzx, r4.xxxx, r5.xyzx
  56: mad r5.xyz, cb3[r4.w + 2].xyzx, r4.zzzz, r5.xyzx
  57: add r5.xyz, r5.xyzx, cb3[r4.w + 3].xyzx
  58: lt r4.w, l(0.000000), cb3[27].y
  59: if_nz r4.w
  60:   eq r4.w, cb3[27].y, l(1.000000)
  61:   if_nz r4.w
  62:     add r6.xyzw, r5.xyxy, cb3[25].xyzw
  63:     sample_c_lz r7.x, r6.xyxx, t4.xxxx, s0, r5.z
  64:     sample_c_lz r7.y, r6.zwzz, t4.xxxx, s0, r5.z
  65:     add r6.xyzw, r5.xyxy, cb3[26].xyzw
  66:     sample_c_lz r7.z, r6.xyxx, t4.xxxx, s0, r5.z
  67:     sample_c_lz r7.w, r6.zwzz, t4.xxxx, s0, r5.z
  68:     dp4 r4.w, r7.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
  69:   else 
  70:     eq r5.w, cb3[27].y, l(2.000000)
  71:     if_nz r5.w
  72:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
  73:       round_ni r6.xy, r6.xyxx
  74:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
  75:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
  76:       mul r8.xyzw, r7.xxzz, r7.xxzz
  77:       mul r7.xz, r8.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
  78:       mad r8.xy, r8.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r6.zwzz
  79:       add r8.zw, -r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  80:       min r9.xy, r6.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
  81:       mad r9.xy, -r9.xyxx, r9.xyxx, r8.zwzz
  82:       max r6.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
  83:       mad r6.zw, -r6.zzzw, r6.zzzw, r7.yyyw
  84:       add r9.xy, r9.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
  85:       add r6.zw, r6.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
  86:       mul r10.xy, r8.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  87:       mul r8.xy, r8.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  88:       mul r9.xy, r9.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
  89:       mul r11.xy, r6.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
  90:       mul r6.zw, r7.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
  91:       mov r10.z, r9.x
  92:       mov r10.w, r6.z
  93:       mov r8.z, r11.x
  94:       mov r8.w, r7.x
  95:       add r12.xyzw, r8.zwxz, r10.zwxz
  96:       mov r9.z, r10.y
  97:       mov r9.w, r6.w
  98:       mov r11.z, r8.y
  99:       mov r11.w, r7.z
 100:       add r7.xyz, r9.zywz, r11.zywz
 101:       div r8.xyz, r8.xzwx, r12.zwyz
 102:       add r8.xyz, r8.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 103:       div r9.xyz, r11.zywz, r7.xyzx
 104:       add r9.xyz, r9.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 105:       mul r8.xyz, r8.yxzy, cb3[28].xxxx
 106:       mul r9.xyz, r9.xyzx, cb3[28].yyyy
 107:       mov r8.w, r9.x
 108:       mad r10.xyzw, r6.xyxy, cb3[28].xyxy, r8.ywxw
 109:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r8.zzzw
 110:       mov r9.w, r8.y
 111:       mov r8.yw, r9.yyyz
 112:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyzy
 113:       mad r9.xyzw, r6.xyxy, cb3[28].xyxy, r9.wywz
 114:       mad r8.xyzw, r6.xyxy, cb3[28].xyxy, r8.xwzw
 115:       mul r13.xyzw, r7.xxxy, r12.zwyz
 116:       mul r14.xyzw, r7.yyzz, r12.xyzw
 117:       mul r5.w, r7.z, r12.y
 118:       sample_c_lz r6.x, r10.xyxx, t4.xxxx, s0, r5.z
 119:       sample_c_lz r6.y, r10.zwzz, t4.xxxx, s0, r5.z
 120:       mul r6.y, r6.y, r13.y
 121:       mad r6.x, r13.x, r6.x, r6.y
 122:       sample_c_lz r6.y, r6.zwzz, t4.xxxx, s0, r5.z
 123:       mad r6.x, r13.z, r6.y, r6.x
 124:       sample_c_lz r6.y, r9.xyxx, t4.xxxx, s0, r5.z
 125:       mad r6.x, r13.w, r6.y, r6.x
 126:       sample_c_lz r6.y, r11.xyxx, t4.xxxx, s0, r5.z
 127:       mad r6.x, r14.x, r6.y, r6.x
 128:       sample_c_lz r6.y, r11.zwzz, t4.xxxx, s0, r5.z
 129:       mad r6.x, r14.y, r6.y, r6.x
 130:       sample_c_lz r6.y, r9.zwzz, t4.xxxx, s0, r5.z
 131:       mad r6.x, r14.z, r6.y, r6.x
 132:       sample_c_lz r6.y, r8.xyxx, t4.xxxx, s0, r5.z
 133:       mad r6.x, r14.w, r6.y, r6.x
 134:       sample_c_lz r6.y, r8.zwzz, t4.xxxx, s0, r5.z
 135:       mad r4.w, r5.w, r6.y, r6.x
 136:     else 
 137:       mad r6.xy, r5.xyxx, cb3[28].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 138:       round_ni r6.xy, r6.xyxx
 139:       mad r6.zw, r5.xxxy, cb3[28].zzzw, -r6.xxxy
 140:       add r7.xyzw, r6.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 141:       mul r8.xyzw, r7.xxzz, r7.xxzz
 142:       mul r9.yw, r8.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 143:       mad r7.xz, r8.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r6.zzwz
 144:       add r8.xy, -r6.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 145:       min r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 146:       mad r8.xy, -r8.zwzz, r8.zwzz, r8.xyxx
 147:       max r8.zw, r6.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 148:       mad r7.yw, -r8.zzzw, r8.zzzw, r7.yyyw
 149:       add r8.xy, r8.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 150:       add r7.yw, r7.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 151:       mul r10.z, r7.y, l(0.081632)
 152:       mul r11.xyz, r7.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 153:       mul r7.xy, r8.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 154:       mov r10.x, r11.y
 155:       mad r10.yw, r6.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 156:       mad r8.xz, r6.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 157:       mov r8.y, r7.x
 158:       mov r8.w, r9.y
 159:       add r10.xyzw, r8.xyzw, r10.xyzw
 160:       mad r11.yw, r6.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 161:       mad r9.xz, r6.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 162:       mov r9.y, r7.y
 163:       add r7.xyzw, r9.xyzw, r11.xyzw
 164:       div r8.xyzw, r8.xyzw, r10.xyzw
 165:       add r8.xyzw, r8.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 166:       div r9.xyzw, r9.xyzw, r7.xyzw
 167:       add r9.xyzw, r9.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 168:       mul r8.xyzw, r8.wxyz, cb3[28].xxxx
 169:       mul r9.xyzw, r9.xwyz, cb3[28].yyyy
 170:       mov r11.xzw, r8.yyzw
 171:       mov r11.y, r9.x
 172:       mad r12.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 173:       mad r6.zw, r6.xxxy, cb3[28].xxxy, r11.wwwy
 174:       mov r8.y, r11.y
 175:       mov r11.y, r9.z
 176:       mad r13.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 177:       mad r14.xy, r6.xyxx, cb3[28].xyxx, r11.wyww
 178:       mov r8.z, r11.y
 179:       mad r15.xyzw, r6.xyxy, cb3[28].xyxy, r8.xyxz
 180:       mov r11.y, r9.w
 181:       mad r16.xyzw, r6.xyxy, cb3[28].xyxy, r11.xyzy
 182:       mad r8.yz, r6.xxyx, cb3[28].xxyx, r11.wwyw
 183:       mov r8.w, r11.y
 184:       mad r14.zw, r6.xxxy, cb3[28].xxxy, r8.xxxw
 185:       mov r9.xzw, r11.xxzw
 186:       mad r11.xyzw, r6.xyxy, cb3[28].xyxy, r9.xyzy
 187:       mad r9.zw, r6.xxxy, cb3[28].xxxy, r9.wwwy
 188:       mov r9.x, r8.x
 189:       mad r6.xy, r6.xyxx, cb3[28].xyxx, r9.xyxx
 190:       mul r17.xyzw, r7.xxxx, r10.xyzw
 191:       mul r18.xyzw, r7.yyyy, r10.xyzw
 192:       mul r19.xyzw, r7.zzzz, r10.xyzw
 193:       mul r7.xyzw, r7.wwww, r10.xyzw
 194:       sample_c_lz r5.w, r12.xyxx, t4.xxxx, s0, r5.z
 195:       sample_c_lz r8.x, r12.zwzz, t4.xxxx, s0, r5.z
 196:       mul r8.x, r8.x, r17.y
 197:       mad r5.w, r17.x, r5.w, r8.x
 198:       sample_c_lz r6.z, r6.zwzz, t4.xxxx, s0, r5.z
 199:       mad r5.w, r17.z, r6.z, r5.w
 200:       sample_c_lz r6.z, r15.xyxx, t4.xxxx, s0, r5.z
 201:       mad r5.w, r17.w, r6.z, r5.w
 202:       sample_c_lz r6.z, r13.xyxx, t4.xxxx, s0, r5.z
 203:       mad r5.w, r18.x, r6.z, r5.w
 204:       sample_c_lz r6.z, r13.zwzz, t4.xxxx, s0, r5.z
 205:       mad r5.w, r18.y, r6.z, r5.w
 206:       sample_c_lz r6.z, r14.xyxx, t4.xxxx, s0, r5.z
 207:       mad r5.w, r18.z, r6.z, r5.w
 208:       sample_c_lz r6.z, r15.zwzz, t4.xxxx, s0, r5.z
 209:       mad r5.w, r18.w, r6.z, r5.w
 210:       sample_c_lz r6.z, r16.xyxx, t4.xxxx, s0, r5.z
 211:       mad r5.w, r19.x, r6.z, r5.w
 212:       sample_c_lz r6.z, r16.zwzz, t4.xxxx, s0, r5.z
 213:       mad r5.w, r19.y, r6.z, r5.w
 214:       sample_c_lz r6.z, r8.yzyy, t4.xxxx, s0, r5.z
 215:       mad r5.w, r19.z, r6.z, r5.w
 216:       sample_c_lz r6.z, r14.zwzz, t4.xxxx, s0, r5.z
 217:       mad r5.w, r19.w, r6.z, r5.w
 218:       sample_c_lz r6.z, r11.xyxx, t4.xxxx, s0, r5.z
 219:       mad r5.w, r7.x, r6.z, r5.w
 220:       sample_c_lz r6.z, r11.zwzz, t4.xxxx, s0, r5.z
 221:       mad r5.w, r7.y, r6.z, r5.w
 222:       sample_c_lz r6.z, r9.zwzz, t4.xxxx, s0, r5.z
 223:       mad r5.w, r7.z, r6.z, r5.w
 224:       sample_c_lz r6.x, r6.xyxx, t4.xxxx, s0, r5.z
 225:       mad r4.w, r7.w, r6.x, r5.w
 226:     endif 
 227:   endif 
 228: else 
 229:   sample_c_lz r4.w, r5.xyxx, t4.xxxx, s0, r5.z
 230: endif 
 231: add r5.x, -cb3[27].x, l(1.000000)
 232: mad r4.w, r4.w, cb3[27].x, r5.x
 233: ge r5.x, l(0.000000), r5.z
 234: ge r5.y, r5.z, l(1.000000)
 235: or r5.x, r5.y, r5.x
 236: dp3 r5.y, r2.yzwy, cb0[6].xyzx
 237: min r5.z, cb2[11].z, l(4.000000)
 238: add r5.w, cb4[9].w, -cb4[10].x
 239: add r6.x, cb4[9].w, cb4[10].x
 240: add r6.x, -r5.w, r6.x
 241: add r5.y, -r5.w, r5.y
 242: div r6.x, l(1.000000, 1.000000, 1.000000, 1.000000), r6.x
 243: mul_sat r5.y, r5.y, r6.x
 244: mad r6.y, r5.y, l(-2.000000), l(3.000000)
 245: mul r5.y, r5.y, r5.y
 246: mul r5.y, r5.y, r6.y
 247: mul r5.y, r1.w, r5.y
 248: ne r6.yz, l(0.000000, 0.000000, 0.000000, 0.000000), cb4[0].xxyx
 249: mad r6.w, r5.y, l(0.500000), l(0.500000)
 250: movc r5.y, r6.y, r6.w, r5.y
 251: ne r6.w, cb4[10].y, l(0.000000)
 252: sincos r7.x, r8.x, cb4[10].y
 253: mov r9.x, -r7.x
 254: mov r9.y, r8.x
 255: dp2 r8.x, cb0[6].zxzz, r9.xyxx
 256: mov r9.z, r7.x
 257: dp2 r8.y, cb0[6].zxzz, r9.yzyy
 258: movc r7.xy, r6.wwww, r8.xyxx, cb0[6].xzxx
 259: add r7.z, -cb0[6].y, cb2[1].y
 260: lt r7.z, r7.z, l(0.000000)
 261: movc r7.z, r7.z, l(1.000000), l(-1.000000)
 262: dp2 r7.w, cb2[2].xzxx, r7.xyxx
 263: dp2 r7.x, cb2[0].xzxx, r7.xyxx
 264: mul r7.xw, r7.zzzz, r7.xxxw
 265: lt r7.x, l(0.000000), r7.x
 266: movc r7.x, r7.x, r3.x, r2.x
 267: ge r7.y, cb4[10].z, l(1.000000)
 268: movc r7.y, r7.y, l(0.500000), l(-0.500000)
 269: mad r7.z, r7.y, r7.w, l(0.500000)
 270: ge r7.w, r7.z, -r7.z
 271: movc r7.w, r7.w, l(1.000000), l(-1.000000)
 272: mul r7.z, r7.w, r7.z
 273: frc r7.z, r7.z
 274: mul r7.z, r7.z, r7.w
 275: ge r7.x, r7.x, r7.z
 276: and r7.x, r7.x, l(0x3f800000)
 277: movc r5.y, r6.z, r7.x, r5.y
 278: add r4.w, r4.w, l(-1.000000)
 279: mad r4.w, cb4[10].w, r4.w, l(1.000000)
 280: movc r4.w, r5.x, l(1.000000), r4.w
 281: mul r4.w, r4.w, r5.y
 282: add r7.xzw, -cb4[11].yyzw, l(1.000000, 0.000000, 1.000000, 1.000000)
 283: mad r8.xyz, r4.wwww, r7.xzwx, cb4[11].yzwy
 284: mul r5.xyz, r5.zzzz, r8.xyzx
 285: mov_sat r8.xyz, cb0[7].xyzx
 286: min r4.w, cb0[11].x, cb2[11].y
 287: ftoi r4.w, r4.w
 288: mov r10.xyz, l(0,0,0,0)
 289: mov r8.w, l(0)
 290: loop 
 291:   ige r9.w, r8.w, r4.w
 292:   breakc_nz r9.w
 293:   ushr r9.w, r8.w, l(2)
 294:   and r10.w, r8.w, l(3)
 295:   dp4 r9.w, cb2[r9.w + 12].xyzw, icb[r10.w + 0].xyzw
 296:   ftoi r9.w, r9.w
 297:   mad r11.xyz, -v1.xyzx, cb1[r9.w + 0].wwww, cb1[r9.w + 0].xyzx
 298:   dp3 r10.w, r11.xyzx, r11.xyzx
 299:   max r10.w, r10.w, l(0.000061)
 300:   rsq r11.w, r10.w
 301:   mul r12.xyz, r11.wwww, r11.xyzx
 302:   div r11.x, l(1.000000, 1.000000, 1.000000, 1.000000), r10.w
 303:   mul r10.w, r10.w, cb1[r9.w + 512].x
 304:   mad r10.w, -r10.w, r10.w, l(1.000000)
 305:   max r10.w, r10.w, l(0.000000)
 306:   mul r10.w, r10.w, r10.w
 307:   mul r10.w, r10.w, r11.x
 308:   dp3 r11.x, cb1[r9.w + 768].xyzx, r12.xyzx
 309:   mad_sat r11.x, r11.x, cb1[r9.w + 512].z, cb1[r9.w + 512].w
 310:   mul r11.x, r11.x, r11.x
 311:   mul r10.w, r10.w, r11.x
 312:   ftoi r11.x, cb3[r9.w + 33].w
 313:   ige r11.z, r11.x, l(0)
 314:   if_nz r11.z
 315:     ne r11.z, l(0.000000, 0.000000, 0.000000, 0.000000), cb3[r9.w + 33].z
 316:     if_nz r11.z
 317:       round_z r11.z, cb3[r9.w + 33].w
 318:       add r11.z, r11.z, l(1.000000)
 319:       ftoi r11.x, r11.z
 320:     endif 
 321:     ishl r11.x, r11.x, l(2)
 322:     mul r13.xyzw, r4.yyyy, cb3[r11.x + 290].xyzw
 323:     mad r13.xyzw, cb3[r11.x + 289].xyzw, r4.xxxx, r13.xyzw
 324:     mad r13.xyzw, cb3[r11.x + 291].xyzw, r4.zzzz, r13.xyzw
 325:     add r13.xyzw, r13.xyzw, cb3[r11.x + 292].xyzw
 326:     div r13.xyz, r13.xyzx, r13.wwww
 327:     lt r11.x, l(0.000000), cb3[r9.w + 33].y
 328:     if_nz r11.x
 329:       eq r11.x, l(1.000000), cb3[r9.w + 33].y
 330:       if_nz r11.x
 331:         add r14.xyzw, r13.xyxy, cb3[29].xyzw
 332:         sample_c_lz r15.x, r14.xyxx, t5.xxxx, s0, r13.z
 333:         sample_c_lz r15.y, r14.zwzz, t5.xxxx, s0, r13.z
 334:         add r14.xyzw, r13.xyxy, cb3[30].xyzw
 335:         sample_c_lz r15.z, r14.xyxx, t5.xxxx, s0, r13.z
 336:         sample_c_lz r15.w, r14.zwzz, t5.xxxx, s0, r13.z
 337:         dp4 r11.x, r15.xyzw, l(0.250000, 0.250000, 0.250000, 0.250000)
 338:       else 
 339:         eq r11.z, l(2.000000), cb3[r9.w + 33].y
 340:         if_nz r11.z
 341:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 342:           round_ni r14.xy, r14.xyxx
 343:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 344:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 345:           mul r16.xyzw, r15.xxzz, r15.xxzz
 346:           mul r15.xz, r16.yywy, l(0.080000, 0.000000, 0.080000, 0.000000)
 347:           mad r16.xy, r16.xzxx, l(0.500000, 0.500000, 0.000000, 0.000000), -r14.zwzz
 348:           add r16.zw, -r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 349:           min r17.xy, r14.zwzz, l(0.000000, 0.000000, 0.000000, 0.000000)
 350:           mad r17.xy, -r17.xyxx, r17.xyxx, r16.zwzz
 351:           max r14.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 352:           mad r14.zw, -r14.zzzw, r14.zzzw, r15.yyyw
 353:           add r17.xy, r17.xyxx, l(1.000000, 1.000000, 0.000000, 0.000000)
 354:           add r14.zw, r14.zzzw, l(0.000000, 0.000000, 1.000000, 1.000000)
 355:           mul r18.xy, r16.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 356:           mul r16.xy, r16.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 357:           mul r17.xy, r17.xyxx, l(0.160000, 0.160000, 0.000000, 0.000000)
 358:           mul r19.xy, r14.zwzz, l(0.160000, 0.160000, 0.000000, 0.000000)
 359:           mul r14.zw, r15.yyyw, l(0.000000, 0.000000, 0.160000, 0.160000)
 360:           mov r18.z, r17.x
 361:           mov r18.w, r14.z
 362:           mov r16.z, r19.x
 363:           mov r16.w, r15.x
 364:           add r20.xyzw, r16.zwxz, r18.zwxz
 365:           mov r17.z, r18.y
 366:           mov r17.w, r14.w
 367:           mov r19.z, r16.y
 368:           mov r19.w, r15.z
 369:           add r15.xyz, r17.zywz, r19.zywz
 370:           div r16.xyz, r16.xzwx, r20.zwyz
 371:           add r16.xyz, r16.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 372:           div r17.xyz, r19.zywz, r15.xyzx
 373:           add r17.xyz, r17.xyzx, l(-2.500000, -0.500000, 1.500000, 0.000000)
 374:           mul r16.xyz, r16.yxzy, cb3[32].xxxx
 375:           mul r17.xyz, r17.xyzx, cb3[32].yyyy
 376:           mov r16.w, r17.x
 377:           mad r18.xyzw, r14.xyxy, cb3[32].xyxy, r16.ywxw
 378:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r16.zzzw
 379:           mov r17.w, r16.y
 380:           mov r16.yw, r17.yyyz
 381:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyzy
 382:           mad r17.xyzw, r14.xyxy, cb3[32].xyxy, r17.wywz
 383:           mad r16.xyzw, r14.xyxy, cb3[32].xyxy, r16.xwzw
 384:           mul r21.xyzw, r15.xxxy, r20.zwyz
 385:           mul r22.xyzw, r15.yyzz, r20.xyzw
 386:           mul r11.z, r15.z, r20.y
 387:           sample_c_lz r12.w, r18.xyxx, t5.xxxx, s0, r13.z
 388:           sample_c_lz r13.w, r18.zwzz, t5.xxxx, s0, r13.z
 389:           mul r13.w, r13.w, r21.y
 390:           mad r12.w, r21.x, r12.w, r13.w
 391:           sample_c_lz r13.w, r14.zwzz, t5.xxxx, s0, r13.z
 392:           mad r12.w, r21.z, r13.w, r12.w
 393:           sample_c_lz r13.w, r17.xyxx, t5.xxxx, s0, r13.z
 394:           mad r12.w, r21.w, r13.w, r12.w
 395:           sample_c_lz r13.w, r19.xyxx, t5.xxxx, s0, r13.z
 396:           mad r12.w, r22.x, r13.w, r12.w
 397:           sample_c_lz r13.w, r19.zwzz, t5.xxxx, s0, r13.z
 398:           mad r12.w, r22.y, r13.w, r12.w
 399:           sample_c_lz r13.w, r17.zwzz, t5.xxxx, s0, r13.z
 400:           mad r12.w, r22.z, r13.w, r12.w
 401:           sample_c_lz r13.w, r16.xyxx, t5.xxxx, s0, r13.z
 402:           mad r12.w, r22.w, r13.w, r12.w
 403:           sample_c_lz r13.w, r16.zwzz, t5.xxxx, s0, r13.z
 404:           mad r11.x, r11.z, r13.w, r12.w
 405:         else 
 406:           mad r14.xy, r13.xyxx, cb3[32].zwzz, l(0.500000, 0.500000, 0.000000, 0.000000)
 407:           round_ni r14.xy, r14.xyxx
 408:           mad r14.zw, r13.xxxy, cb3[32].zzzw, -r14.xxxy
 409:           add r15.xyzw, r14.zzww, l(0.500000, 1.000000, 0.500000, 1.000000)
 410:           mul r16.xyzw, r15.xxzz, r15.xxzz
 411:           mul r17.yw, r16.yyyw, l(0.000000, 0.040816, 0.000000, 0.040816)
 412:           mad r15.xz, r16.xxzx, l(0.500000, 0.000000, 0.500000, 0.000000), -r14.zzwz
 413:           add r16.xy, -r14.zwzz, l(1.000000, 1.000000, 0.000000, 0.000000)
 414:           min r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 415:           mad r16.xy, -r16.zwzz, r16.zwzz, r16.xyxx
 416:           max r16.zw, r14.zzzw, l(0.000000, 0.000000, 0.000000, 0.000000)
 417:           mad r15.yw, -r16.zzzw, r16.zzzw, r15.yyyw
 418:           add r16.xy, r16.xyxx, l(2.000000, 2.000000, 0.000000, 0.000000)
 419:           add r15.yw, r15.yyyw, l(0.000000, 2.000000, 0.000000, 2.000000)
 420:           mul r18.z, r15.y, l(0.081632)
 421:           mul r19.xyz, r15.zxwz, l(0.081632, 0.081632, 0.081632, 0.000000)
 422:           mul r15.xy, r16.xyxx, l(0.081632, 0.081632, 0.000000, 0.000000)
 423:           mov r18.x, r19.y
 424:           mad r18.yw, r14.zzzz, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 425:           mad r16.xz, r14.zzzz, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 426:           mov r16.y, r15.x
 427:           mov r16.w, r17.y
 428:           add r18.xyzw, r16.xyzw, r18.xyzw
 429:           mad r19.yw, r14.wwww, l(0.000000, -0.081632, 0.000000, 0.081632), l(0.000000, 0.163264, 0.000000, 0.081632)
 430:           mad r17.xz, r14.wwww, l(-0.081632, 0.000000, 0.081632, 0.000000), l(0.081632, 0.000000, 0.163264, 0.000000)
 431:           mov r17.y, r15.y
 432:           add r15.xyzw, r17.xyzw, r19.xyzw
 433:           div r16.xyzw, r16.xyzw, r18.xyzw
 434:           add r16.xyzw, r16.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 435:           div r17.xyzw, r17.xyzw, r15.xyzw
 436:           add r17.xyzw, r17.xyzw, l(-3.500000, -1.500000, 0.500000, 2.500000)
 437:           mul r16.xyzw, r16.wxyz, cb3[32].xxxx
 438:           mul r17.xyzw, r17.xwyz, cb3[32].yyyy
 439:           mov r19.xzw, r16.yyzw
 440:           mov r19.y, r17.x
 441:           mad r20.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 442:           mad r14.zw, r14.xxxy, cb3[32].xxxy, r19.wwwy
 443:           mov r16.y, r19.y
 444:           mov r19.y, r17.z
 445:           mad r21.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 446:           mad r22.xy, r14.xyxx, cb3[32].xyxx, r19.wyww
 447:           mov r16.z, r19.y
 448:           mad r23.xyzw, r14.xyxy, cb3[32].xyxy, r16.xyxz
 449:           mov r19.y, r17.w
 450:           mad r24.xyzw, r14.xyxy, cb3[32].xyxy, r19.xyzy
 451:           mad r16.yz, r14.xxyx, cb3[32].xxyx, r19.wwyw
 452:           mov r16.w, r19.y
 453:           mad r22.zw, r14.xxxy, cb3[32].xxxy, r16.xxxw
 454:           mov r17.xzw, r19.xxzw
 455:           mad r19.xyzw, r14.xyxy, cb3[32].xyxy, r17.xyzy
 456:           mad r17.zw, r14.xxxy, cb3[32].xxxy, r17.wwwy
 457:           mov r17.x, r16.x
 458:           mad r14.xy, r14.xyxx, cb3[32].xyxx, r17.xyxx
 459:           mul r25.xyzw, r15.xxxx, r18.xyzw
 460:           mul r26.xyzw, r15.yyyy, r18.xyzw
 461:           mul r27.xyzw, r15.zzzz, r18.xyzw
 462:           mul r15.xyzw, r15.wwww, r18.xyzw
 463:           sample_c_lz r11.z, r20.xyxx, t5.xxxx, s0, r13.z
 464:           sample_c_lz r12.w, r20.zwzz, t5.xxxx, s0, r13.z
 465:           mul r12.w, r12.w, r25.y
 466:           mad r11.z, r25.x, r11.z, r12.w
 467:           sample_c_lz r12.w, r14.zwzz, t5.xxxx, s0, r13.z
 468:           mad r11.z, r25.z, r12.w, r11.z
 469:           sample_c_lz r12.w, r23.xyxx, t5.xxxx, s0, r13.z
 470:           mad r11.z, r25.w, r12.w, r11.z
 471:           sample_c_lz r12.w, r21.xyxx, t5.xxxx, s0, r13.z
 472:           mad r11.z, r26.x, r12.w, r11.z
 473:           sample_c_lz r12.w, r21.zwzz, t5.xxxx, s0, r13.z
 474:           mad r11.z, r26.y, r12.w, r11.z
 475:           sample_c_lz r12.w, r22.xyxx, t5.xxxx, s0, r13.z
 476:           mad r11.z, r26.z, r12.w, r11.z
 477:           sample_c_lz r12.w, r23.zwzz, t5.xxxx, s0, r13.z
 478:           mad r11.z, r26.w, r12.w, r11.z
 479:           sample_c_lz r12.w, r24.xyxx, t5.xxxx, s0, r13.z
 480:           mad r11.z, r27.x, r12.w, r11.z
 481:           sample_c_lz r12.w, r24.zwzz, t5.xxxx, s0, r13.z
 482:           mad r11.z, r27.y, r12.w, r11.z
 483:           sample_c_lz r12.w, r16.yzyy, t5.xxxx, s0, r13.z
 484:           mad r11.z, r27.z, r12.w, r11.z
 485:           sample_c_lz r12.w, r22.zwzz, t5.xxxx, s0, r13.z
 486:           mad r11.z, r27.w, r12.w, r11.z
 487:           sample_c_lz r12.w, r19.xyxx, t5.xxxx, s0, r13.z
 488:           mad r11.z, r15.x, r12.w, r11.z
 489:           sample_c_lz r12.w, r19.zwzz, t5.xxxx, s0, r13.z
 490:           mad r11.z, r15.y, r12.w, r11.z
 491:           sample_c_lz r12.w, r17.zwzz, t5.xxxx, s0, r13.z
 492:           mad r11.z, r15.z, r12.w, r11.z
 493:           sample_c_lz r12.w, r14.xyxx, t5.xxxx, s0, r13.z
 494:           mad r11.x, r15.w, r12.w, r11.z
 495:         endif 
 496:       endif 
 497:     else 
 498:       sample_c_lz r11.x, r13.xyxx, t5.xxxx, s0, r13.z
 499:     endif 
 500:     add r11.z, l(1.000000), -cb3[r9.w + 33].x
 501:     mad r11.x, r11.x, cb3[r9.w + 33].x, r11.z
 502:     ge r11.z, l(0.000000), r13.z
 503:     ge r12.w, r13.z, l(1.000000)
 504:     or r11.z, r11.z, r12.w
 505:     movc r11.x, r11.z, l(1.000000), r11.x
 506:   else 
 507:     mov r11.x, l(1.000000)
 508:   endif 
 509:   dp3 r11.z, r2.yzwy, r12.xyzx
 510:   min r10.w, r10.w, l(4.000000)
 511:   add r11.z, -r5.w, r11.z
 512:   mul_sat r11.z, r6.x, r11.z
 513:   mad r12.y, r11.z, l(-2.000000), l(3.000000)
 514:   mul r11.z, r11.z, r11.z
 515:   mul r11.z, r11.z, r12.y
 516:   mul r11.z, r1.w, r11.z
 517:   mad r12.y, r11.z, l(0.500000), l(0.500000)
 518:   movc r11.z, r6.y, r12.y, r11.z
 519:   dp2 r13.x, r12.zxzz, r9.xyxx
 520:   dp2 r13.y, r12.zxzz, r9.yzyy
 521:   movc r12.xy, r6.wwww, r13.xyxx, r12.xzxx
 522:   mad r11.y, -r11.y, r11.w, cb2[1].y
 523:   lt r11.y, r11.y, l(0.000000)
 524:   movc r11.y, r11.y, l(1.000000), l(-1.000000)
 525:   dp2 r11.w, cb2[2].xzxx, r12.xyxx
 526:   mul r11.w, r11.y, r11.w
 527:   dp2 r12.x, cb2[0].xzxx, r12.xyxx
 528:   mul r11.y, r11.y, r12.x
 529:   lt r11.y, l(0.000000), r11.y
 530:   movc r11.y, r11.y, r3.x, r2.x
 531:   mad r11.w, r7.y, r11.w, l(0.500000)
 532:   ge r12.x, r11.w, -r11.w
 533:   movc r12.x, r12.x, l(1.000000), l(-1.000000)
 534:   mul r11.w, r11.w, r12.x
 535:   frc r11.w, r11.w
 536:   mul r11.w, r11.w, r12.x
 537:   ge r11.y, r11.y, r11.w
 538:   and r11.y, r11.y, l(0x3f800000)
 539:   movc r11.y, r6.z, r11.y, r11.z
 540:   add r11.x, r11.x, l(-1.000000)
 541:   mad r11.x, cb4[10].w, r11.x, l(1.000000)
 542:   mul r11.x, r11.x, r11.y
 543:   mad r11.xyz, r11.xxxx, r7.xzwx, cb4[11].yzwy
 544:   mul r11.xyz, r10.wwww, r11.xyzx
 545:   mov_sat r12.xyz, cb1[r9.w + 256].xyzx
 546:   mul r11.xyz, r11.xyzx, r12.xyzx
 547:   mad r10.xyz, r11.xyzx, l(0.250000, 0.250000, 0.250000, 0.000000), r10.xyzx
 548:   iadd r8.w, r8.w, l(1)
 549: endloop 
 550: mad r2.xyz, r1.xyzx, r0.xyzx, -r1.xyzx
 551: mad r1.xyz, cb4[4].wwww, r2.xyzx, r1.xyzx
 552: mad r2.xyz, r8.xyzx, r5.xyzx, r10.xyzx
 553: max r2.xyz, r2.xyzx, r3.yzwy
 554: mad r0.xyz, r0.xyzx, r2.xyzx, r1.xyzx
 555: mad r0.xyz, r0.xyzx, cb4[12].yzwy, -cb0[59].xyzx
 556: mad o0.xyz, v1.wwww, r0.xyzx, cb0[59].xyzx
 557: mov o0.w, r0.w
 558: ret 
// Approximately 0 instruction slots used


 }


 // Stats for Vertex shader:
 //        d3d11: 22 math
 Pass {
  Name "ShadowCaster"
  Tags { "LIGHTMODE"="SHADOWCASTER" "QUEUE"="Geometry" "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" "UniversalMaterialType"="Lit" }
  ColorMask 0
  //////////////////////////////////
  //                              //
  //      Compiled programs       //
  //                              //
  //////////////////////////////////
//////////////////////////////////////////////////////
Keywords: <none>
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 22 math, 2 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ShadowBias at 2032
  Vector3 _LightDirection at 2048
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Vector4 _BaseMap_ST at 16
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[129], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[2], immediateIndexed
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 2
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: mul r0.xyz, v0.yyyy, cb1[1].xyzx
   2: mad r0.xyz, cb1[0].xyzx, v0.xxxx, r0.xyzx
   3: mad r0.xyz, cb1[2].xyzx, v0.zzzz, r0.xyzx
   4: add r0.xyz, r0.xyzx, cb1[3].xyzx
   5: mov o1.xyz, r0.xyzx
   6: mad r0.xyz, cb0[128].xyzx, cb0[127].xxxx, r0.xyzx
   7: mov o1.w, l(0)
   8: dp3 r1.x, v1.xyzx, cb1[4].xyzx
   9: dp3 r1.y, v1.xyzx, cb1[5].xyzx
  10: dp3 r1.z, v1.xyzx, cb1[6].xyzx
  11: dp3 r0.w, r1.xyzx, r1.xyzx
  12: max r0.w, r0.w, l(0.000000)
  13: rsq r0.w, r0.w
  14: mul r1.xyz, r0.wwww, r1.xyzx
  15: mov o2.xyz, r1.xyzx
  16: dp3_sat r0.w, cb0[128].xyzx, r1.xyzx
  17: add r0.w, -r0.w, l(1.000000)
  18: mul r0.w, r0.w, cb0[127].y
  19: mad r0.xyz, r1.xyzx, r0.wwww, r0.xyzx
  20: mul r1.xyzw, r0.yyyy, cb0[77].xyzw
  21: mad r1.xyzw, cb0[76].xyzw, r0.xxxx, r1.xyzw
  22: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r1.xyzw
  23: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  24: min o3.z, r0.w, r0.z
  25: mov o3.xyw, r0.xyxw
  26: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float       
// TEXCOORD                 1   xyzw        1     NONE   float       
// TEXCOORD                 2   xyz         2     NONE   float       
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// no Output
      ps_4_0
   0: ret 
// Approximately 0 instruction slots used


 }


 // Stats for Vertex shader:
 //        d3d11: 58 math
 Pass {
  Name "DepthOnly"
  Tags { "LIGHTMODE"="DepthOnly" "QUEUE"="Geometry" "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" "UniversalMaterialType"="Lit" }
  ColorMask 0
  //////////////////////////////////
  //                              //
  //      Compiled programs       //
  //                              //
  //////////////////////////////////
//////////////////////////////////////////////////////
Keywords: <none>
-- Hardware tier variant: Tier 1
-- Vertex shader for "d3d11":
// Stats: 58 math, 3 temp registers
Uses vertex data channel "Vertex"
Uses vertex data channel "Normal"
Uses vertex data channel "TexCoord0"

Set 2D Texture "_OutlineZOffsetMaskTex" to slot 0

Constant Buffer "$Globals" (2064 bytes) on slot 0 {
  Matrix4x4 unity_CameraProjection at 528
  Matrix4x4 glstate_matrix_projection at 960
  Matrix4x4 unity_MatrixV at 1024
  Matrix4x4 unity_MatrixVP at 1216
  Vector4 _ProjectionParams at 336
  Vector4 unity_OrthoParams at 384
}
Constant Buffer "UnityPerDraw" (688 bytes) on slot 1 {
  Matrix4x4 unity_ObjectToWorld at 0
  Matrix4x4 unity_WorldToObject at 64
}
Constant Buffer "UnityPerMaterial" (224 bytes) on slot 2 {
  Float _IsFace at 0
  Vector4 _BaseMap_ST at 16
  Float _OutlineWidth at 192
  Float _OutlineZOffset at 208
  Float _OutlineZOffsetMaskRemapStart at 212
  Float _OutlineZOffsetMaskRemapEnd at 216
}

Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// POSITION                 0   xyz         0     NONE   float   xyz 
// NORMAL                   0   xyz         1     NONE   float   xyz 
// TANGENT                  0   xyzw        2     NONE   float       
// TEXCOORD                 0   xy          3     NONE   float   xy  
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float   xy  
// TEXCOORD                 1   xyzw        1     NONE   float   xyzw
// TEXCOORD                 2   xyz         2     NONE   float   xyz 
// SV_POSITION              0   xyzw        3      POS   float   xyzw
//
      vs_4_0
      dcl_constantbuffer CB0[80], immediateIndexed
      dcl_constantbuffer CB1[7], immediateIndexed
      dcl_constantbuffer CB2[14], immediateIndexed
      dcl_sampler s0, mode_default
      dcl_resource_texture2d (float,float,float,float) t0
      dcl_input v0.xyz
      dcl_input v1.xyz
      dcl_input v3.xy
      dcl_output o0.xy
      dcl_output o1.xyzw
      dcl_output o2.xyz
      dcl_output_siv o3.xyzw, position
      dcl_temps 3
   0: mad o0.xy, v3.xyxx, cb2[1].xyxx, cb2[1].zwzz
   1: div r0.x, l(1.000000, 1.000000, 1.000000, 1.000000), cb0[34].y
   2: max r0.y, |r0.x|, l(1.000000)
   3: div r0.y, l(1.000000, 1.000000, 1.000000, 1.000000), r0.y
   4: min r0.z, |r0.x|, l(1.000000)
   5: mul r0.y, r0.y, r0.z
   6: mul r0.z, r0.y, r0.y
   7: mad r0.w, r0.z, l(0.020835), l(-0.085133)
   8: mad r0.w, r0.z, r0.w, l(0.180141)
   9: mad r0.w, r0.z, r0.w, l(-0.330299)
  10: mad r0.z, r0.z, r0.w, l(0.999866)
  11: mul r0.w, r0.z, r0.y
  12: mad r0.w, r0.w, l(-2.000000), l(1.570796)
  13: lt r1.x, l(1.000000), |r0.x|
  14: min r0.x, r0.x, l(1.000000)
  15: lt r0.x, r0.x, -r0.x
  16: and r0.w, r0.w, r1.x
  17: mad r0.y, r0.y, r0.z, r0.w
  18: movc r0.x, r0.x, -r0.y, r0.y
  19: mul r0.yzw, v0.yyyy, cb1[1].xxyz
  20: mad r0.yzw, cb1[0].xxyz, v0.xxxx, r0.yyzw
  21: mad r0.yzw, cb1[2].xxyz, v0.zzzz, r0.yyzw
  22: add r0.yzw, r0.yyzw, cb1[3].xxyz
  23: mul r1.x, r0.z, cb0[65].z
  24: mad r1.x, cb0[64].z, r0.y, r1.x
  25: mad r1.x, cb0[66].z, r0.w, r1.x
  26: add r1.x, r1.x, cb0[67].z
  27: min r1.x, |r1.x|, l(1.000000)
  28: mul r0.x, r0.x, r1.x
  29: mul r0.x, r0.x, l(114.594940)
  30: min r1.x, |cb0[24].y|, l(1.000000)
  31: mul r1.x, r1.x, l(50.000000)
  32: eq r1.y, cb0[24].w, l(0.000000)
  33: movc r0.x, r1.y, r0.x, r1.x
  34: mul r0.x, r0.x, cb2[12].x
  35: mul r0.x, r0.x, l(0.000050)
  36: dp3 r2.x, v1.xyzx, cb1[4].xyzx
  37: dp3 r2.y, v1.xyzx, cb1[5].xyzx
  38: dp3 r2.z, v1.xyzx, cb1[6].xyzx
  39: dp3 r1.x, r2.xyzx, r2.xyzx
  40: max r1.x, r1.x, l(0.000000)
  41: rsq r1.x, r1.x
  42: mul r1.xzw, r1.xxxx, r2.xxyz
  43: mad r0.xyz, r1.xzwx, r0.xxxx, r0.yzwy
  44: mov o2.xyz, r1.xzwx
  45: mov o1.xyz, r0.xyzx
  46: mov o1.w, l(0)
  47: mul r2.xyzw, r0.yyyy, cb0[77].xyzw
  48: mad r2.xyzw, cb0[76].xyzw, r0.xxxx, r2.xyzw
  49: mad r0.xyzw, cb0[78].xyzw, r0.zzzz, r2.xyzw
  50: add r0.xyzw, r0.xyzw, cb0[79].xyzw
  51: sample_l r2.xyzw, v3.xyxx, t0.xyzw, s0, l(0.000000)
  52: add r1.x, -r2.x, l(1.000000)
  53: add r1.x, r1.x, -cb2[13].y
  54: add r1.z, -cb2[13].y, cb2[13].z
  55: div_sat r1.x, r1.x, r1.z
  56: mul r1.z, cb2[0].x, l(0.030000)
  57: mad r1.x, cb2[13].x, r1.x, r1.z
  58: add r1.z, -r0.w, -r1.x
  59: div r1.x, -r1.x, cb0[21].z
  60: add r0.z, r0.z, r1.x
  61: mad r1.x, r1.z, cb0[62].z, cb0[63].z
  62: mul r1.x, r0.w, r1.x
  63: mov o3.xyw, r0.xyxw
  64: div r0.x, r1.x, -r1.z
  65: movc o3.z, r1.y, r0.x, r0.z
  66: ret 
// Approximately 0 instruction slots used


-- Hardware tier variant: Tier 1
-- Fragment shader for "d3d11":
Shader Disassembly:
//
// Generated by Microsoft (R) D3D Shader Disassembler
//
//
// Input signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// TEXCOORD                 0   xy          0     NONE   float       
// TEXCOORD                 1   xyzw        1     NONE   float       
// TEXCOORD                 2   xyz         2     NONE   float       
// SV_POSITION              0   xyzw        3      POS   float       
//
//
// Output signature:
//
// Name                 Index   Mask Register SysValue  Format   Used
// -------------------- ----- ------ -------- -------- ------- ------
// no Output
      ps_4_0
   0: ret 
// Approximately 0 instruction slots used


 }
}
Fallback "Hidden/Universal Render Pipeline/FallbackError"
}
