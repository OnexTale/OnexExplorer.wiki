### [WIP] ###

NStg, NStgeData

Coordinates may not be in right order (maybe its YZX instead of XZY etc.)

```CPP
struct FileWithoutAnimation	//if there is an animation, moving meshes are malformed (wrong postion&textures, but the model from vertices is ok)
{
	Header h;
	
	Vertex[h.vCount] vertices;
	UVCoord[h.vCount] uvMap;
	VNormal[h.vCount] vNormals;
	
	short gCount;
	Group[gCount] groups;
	
	short cCount; //cameras count
	Camera[cCount] cameras;
	
	short cuCount; //camera? unknown count
	char[cuCount*0x0E] cu;
	
	short cu2Count; //camera? unknown2 count
	char[cu2Count*0x0E] cu2;
	
	short unknown0000;
	
	short tCount;	//texture count
	Texture[tCount] textures;
	
	malformedTexture[cCount];	//probably wrong, but I don't think I can define it without knowing animations
}

struct Header
{
	float render_min_x;
	float render_min_z;
	float render_min_y;
	
	float render_max_x;
	float render_max_z;
	float render_max_y;
	
	float placing_point_x;	//?
	float placing_point_z;	//?
	float placing_point_y;	//?
	
	float unknown;	//maybe related to @up?
	
	short unknown;
	short unknown;
	short unknown;
	short unknown;
	
	float uvMapScale;
	
	short vCount; //vertices count
};

struct Vertex
{
	float x;
	float y;
	float z;
};

struct UVCoord
{
	short u;	//* uvMapScale
	short v;	//1.0 - v * uvMapScale, need to inverse
};

struct VNormal
{
	char x;		//packed float into byte, divide by 0x7F to "unpack"
	char y;
	char z;
};

struct Face
{
	short v;
	short vt;
	short vn;
};

struct Group	//(mesh)
{
	short iCount;	//indices count
	Face[iCount/3] faces;
};

struct Quaternion
{
	short y;	//packed floats into shorts, divide by 0x7FFF (or 0x7FFD, I don't remember) to "unpack".
	short z;
	short x;
	short s;	//scalar (?), also called 'w coordinate' sometimes
};

struct Camera
{
	float x;
	float y;
	float z;
	Quaternion rotation;
	float scale_x;	//?
	float scale_y;	//?
	float scale_z;	//?
};

struct Texture
{
	int texture_id;
	bool unknown;
	short parent_group;	//id of group (mesh) to be textured
};

struct malformedTexture	//I don't know everything, it's made so "it can work without errors, not perfectly"
{
	char[0x28] unknown;
	short tCount2;
	Texture[tCount2] textures;
};
```