`..................`

`float4 fetch_c(int2 uv)`
`{`
	`return Texture.Load(int3(uv, 0));`
`}`
 `int fetch_raw_depth(int2 xy)`
`{`
	`float4 col = Texture.Load(int3(xy, 0));`
	`return (int)(col.r * exp2(32.0f));`
`}`

`.................`

`#if SHADER_MODEL >= 0x400`
`int2 clamp_wrap_uv_depth(int2 uv)`
`{`
 	`// Keep the full precision`
	`// It allow to multiply the ScalingFactor before the 1/16 coeff`
	`int4 mask = int4(MskFix) << 4;`
 	`if (PS_WMS == PS_WMT)`
	`{`
		`if (PS_WMS == 2)`
		`{`
			`uv = clamp(uv, mask.xy, mask.zw);`
		`}`
		`else if (PS_WMS == 3)`
		`{`
			`uv = (uv & mask.xy) | mask.zw;`
		`}`
	`}`
	`else // PS_WMS != PS_WMT`
	`{`
		`if (PS_WMS == 2)`
		`{`
			`uv.x = clamp(uv.x, mask.x, mask.z);`
		`}`
		`else if (PS_WMS == 3)`
		`{`
			`uv.x = (uv.x & mask.x) | mask.z;`
		`}`
 		`if (PS_WMT == 2)`
		`{`
			`uv.y = clamp(uv.y, mask.y, mask.w);`
		`}`
		`else if (PS_WMT == 3)`
		`{`
			`uv.y = (uv.y & mask.y) | mask.w;`
		`}`
	`}`
  	`return uv;`
`}`
 `float4 sample_depth(float2 st)`
`{`
	`float2 uv_f = (float2)(clamp_wrap_uv_depth(int2(st))) /** float2(ScalingFactor.xy)*/ * (float2)(1.0f / 16.0f);`
	`int2 uv = int2(uv_f);`
 	`float4 t = (float4)(0.0f);`
 	`if (PS_DEPTH_FMT == 1)`
	`{`
		`// Based on ps_main11 of convert`
 		`// Convert a GL_FLOAT32 depth texture into a RGBA color texture`
		`const float4 bitSh = float4(exp2(24.0f), exp2(16.0f), exp2(8.0f), exp2(0.0f));`
		`const float4 bitMsk = float4(0.0, 1.0 / 256.0, 1.0 / 256.0, 1.0 / 256.0);`
 		`float4 res = frac((float4)(fetch_c(uv).r) * bitSh);`
 		`t = (res - res.xxyz * bitMsk) * 256.0f;`
	`}`
	`else if (PS_DEPTH_FMT == 2)`
	`{`
		`// Based on ps_main12 of convert`
 		`// Convert a GL_FLOAT32 (only 16 lsb) depth into a RGB5A1 color texture`
		`const float4 bitSh = float4(exp2(32.0f), exp2(27.0f), exp2(22.0f), exp2(17.0f));`
		`const uint4 bitMsk = uint4(0x1F, 0x1F, 0x1F, 0x1);`
		`uint4 color = uint4((float4)(fetch_c(uv).r) * bitSh) & bitMsk;`
 		`t = float4(color) * float4(8.0f, 8.0f, 8.0f, 128.0f);`
	`}`
	`else if (PS_DEPTH_FMT == 3)`
	`{`
		`// Convert a RGBA/RGB5A1 color texture into a RGBA/RGB5A1 color texture`
		`t = fetch_c(uv) * 255.0f;`
	`}`
 	`return t;`
`}`
`#endif`

`...................`

`float4 ps_color(PS_INPUT input)`
`{`
	`datst(input);`
 `#if (PS_FST == 0)`
	`float2 st = input.t.xy / (float2)(input.t.w);`
	`float2 st_int = input.t.zw / (float2)(input.t.w);`
`#else`
	`// Note xy are normalized coordinate`
	`float2 st = input.t.xy;`
	`float2 st_int = input.t.zw;`
`#endif`
`#if PS_DEPTH_FMT > 0`
	`// Integral coordinate`
	`float4 t = sample_depth(st_int);`
`#else`
	`float4 t = sample(input.t.xy, input.t.w);`
`#endif`
 	`float4 c = tfx(t, input.c);`
  	`atst(c);`
 
 	`c = fog(c, input.t.z);`
 
 	`if (PS_COLCLIP == 2)`
 	`{`
 		`c.rgb = 256./255. - c.rgb;`
 	`}`
 	`if (PS_COLCLIP > 0)`
 	`{`
 		`c.rgb *= c.rgb < 128./255;`
 	`}`
 
 	`if(PS_CLR1) // needed for Cd * (As/Ad/F + 1) blending modes`
 	`{`
 		`c.rgb = 1;`
 	`}`
 
 	`return c;`
 `}`
`..............`