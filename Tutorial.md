# PBR Bake Tools Tutorial

This addon has a somewhat simple but important to follow workflow. if the initial steps aren't follow correctly it could throw errors or not work at all

## installation 

- Navigate to the release page on this repository then download the latest release
- go to blender preferences > addons > click on install
- navigate to the directory where you downloaded the zip file, click > install Ad-on
- Click the checkbox next to the name to activate

## Usage

To use this addon, navigate to the Shader Node Editor, open the properties panel and click on PBR Bake

### Section: PBR Bake Setup

This section is dedicated to setting up the scene for optimal baking or resetting it to a more normal state

#### Tile Size
The tile size property represents the tile size in the scene render tab > performance. Larger values are better for emissive baking however I've found values above 256px are unstable

### Setup Baking Scene
This button will 
- Set the render samples to 1
- set the tile size to the tile size property
- turn off direct and indirect under the baking tab

### Reset Baking Scene
This button will
- Set the render samples to 32
- Set the tile size to 16px
- reset direct and indirect under the baking tab

## PBR Bake Textures

This section covers the creation of textures

### Texture Size
This property sets the texture size for all the baking textures

### Create PBR Textures full
This button will create a more full PBR Texture setup including
- Base Color
- Ambient Occlusion
- Specular
- Roughness
- Metalness
- Height

If one or more of these textures are un needed, simply select them and delete them.

### Create PBR Textures ORM
This button will create a PBR texture layout that replaces the Ambient Occlusion, Roughness and Metalness textures with one texture that combines the three

### Add Bake Node
This button creates a Node Group called "PBR Bake" This node has inputs and outputs for 
- Base color
- Ambient Occlusion
- Specular
- Roughness
- Sheen
- Sheen Tint
- Clearcoat
- Clearcoat roughness
- Emission
- Alpha
- Transmission
- Transmission roughness
- Normal 
- ORM

This node is important because it's used to automatically connect the inputs to an emission node then connect it to the material output
When using this node it's important to connect/copy all of your Principled inputs to the the corresponding inputs of this node

The Normal map input requires a *Normal Map* or *Bump Map* node attached to it