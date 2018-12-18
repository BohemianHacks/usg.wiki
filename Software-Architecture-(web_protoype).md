The architecture consists of three major code bases. 1) The __client__ which renders the game and takes the player's input which are converted to game actions. It sends actions to the server and receives updates to the game state from the server. 2) The __server__ handles multiple clients, runs the game loop and persists the game. 3)The __shared__ code base contains data structures and game logic. The later is essential for the server and useful for the client, e.g. the client may be optimistic and perform a player action already without waiting for the server to respond which reduces visual lag for the player.

Please note that this document documents both, the current state of development, but also the planned design. For convenience, the _planned sections are italic_.

# Client-Server Communication

The communication between client and server is handled using **Socket.io**. The client connects to the server and receives an ID (session ID, used for identifying the corresponding player entity) as well as the current world state. On every iteration of the game loop, the server sends the game state to the client. The client sends player actions (e.g. moving the player) to the server.

_The communication should be improved to have the client only receive the parts of the world that are relevant to the client as well as only the diff to the previous state. Furthermore, some form of creating and joining games will be implemented._

# Client

The frontmost component of the client is the canvas, which is used to render the scene. Rendering utilizes **three.js**. The scene is handled in response to server messages or player actions and rendered in the client's render loop. The scene is rendered using meshes based on box geometry for tiles and player entities.

Player actions are received from the listener on the DOM document and processed in the render loop. Camera actions are instead processed by the OrbitControls object.

# Server

The server collects messages from the players and then processes them during the game loop. In every iteration of the game loop the game state is sent to the client.

# Shared

The shared code contains methods for creating a game state and moving the player in the world.