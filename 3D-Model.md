### [WIP] ###

NStg, NStgeData

Coordinates may not be in right order (maybe its YZX instead of XZY etc.)

```CPP
struct File
{
	Header h;
	Vertex[h.vCount] vertices;
	UVCoord[h.vCount] uvMap;
	VNormal[h.vCount] vNormals;
	short gCount;
	Group[gCount] groups;
	//cameras
	//textures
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

struct Group
{
	short iCount;	//indices count
	Face[iCount/3] faces;
};
```