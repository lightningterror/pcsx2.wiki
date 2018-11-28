> PS_OUTPUT ps_main11(PS_INPUT input) // triangular
> {
> 	PS_OUTPUT output;

> 	// Convert a GL_FLOAT32 depth texture into a RGBA color texture
> 	const float4 bitSh = float4(exp2(24.0f), exp2(16.0f), exp2(8.0f), exp2(0.0f));
> 	const float4 bitMsk = float4(0.0, 1.0 / 256.0, 1.0 / 256.0, 1.0 / 256.0);

> 	float4 res = frac(float4(sample_c(input.t).rrrr) * bitSh);

> 	output.c = (res - res.xxyz * bitMsk) * 256.0f / 255.0f;

> 	return output;
> }

> PS_OUTPUT ps_main12(PS_INPUT input)
> {
> 	PS_OUTPUT output;

> 	// Convert a GL_FLOAT32 (only 16 lsb) depth into a RGB5A1 color texture
> 	const float4 bitSh = float4(exp2(32.0f), exp2(27.0f), exp2(22.0f), exp2(17.0f));
> 	const uint4 bitMsk = uint4(0x1F, 0x1F, 0x1F, 0x1);
> 	uint4 color = uint4(float4(sample_c(input.t).rrrr) * bitSh) & bitMsk;

> 	output.c = float4(color) / float4(32.0f, 32.0f, 32.0f, 1.0f);

> 	return output;
> }
> float ps_main13(PS_INPUT input) : SV_Depth
> {
> 	// Convert a RRGBA texture into a float depth texture
> 	// FIXME: I'm afraid of the accuracy
> 	const float4 bitSh = float4(exp2(-32.0f), exp2(-24.0f), exp2(-16.0f), exp2(-8.0f)) * (float4)255.0;
> 	return dot(sample_c(input.t), bitSh);
> }

> float ps_main14(PS_INPUT input) : SV_Depth
> {
> 	// Same as above but without the alpha channel (24 bits Z)

> 	// Convert a RRGBA texture into a float depth texture
> 	const float3 bitSh = float3(exp2(-32.0f), exp2(-24.0f), exp2(-16.0f)) * (float3)255.0;
> 	return dot(sample_c(input.t).rgb, bitSh);
> }

> float ps_main15(PS_INPUT input) : SV_Depth
> {
>     // Same as above but without the A/B channels (16 bits Z)

>     // Convert a RRGBA texture into a float depth texture
>     // FIXME: I'm afraid of the accuracy
>     const float2 bitSh = float2(exp2(-32.0f), exp2(-24.0f)) * (float2)255.0;
>     return dot(sample_c(input.t).rg, bitSh);
> }

> float ps_main16(PS_INPUT input) : SV_Depth
> {
>     // Convert a RGB5A1 (saved as RGBA8) color to a 16 bit Z
>     // FIXME: I'm afraid of the accuracy
>     const float4 bitSh = float4(exp2(-32.0f), exp2(-27.0f), exp2(-22.0f), exp2(-17.0f));
>     // Trunc color to drop useless lsb
>     float4 color = trunc(sample_c(input.t) * (float4)255.0 / float4(8.0f, 8.0f, 8.0f, 128.0f));
> 	return dot(float4(color), bitSh);
> }
