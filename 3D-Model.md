### [WIP] ###

NStg, NStgeData

Coordinates may not be in right order (f.e. maybe its YZX instead of XZY)

struct Header
{

}
struct File
{
	Header h;
	Vertex[h.vCount] vertices;
	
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
}