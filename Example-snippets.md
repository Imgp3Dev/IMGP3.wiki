# A little snippet of Creating a 3D Game with IMGP3 & SFML:


`#include <IMGP3>`

`#include <SFML/Graphics>`

`int main()`

`{`

`P3::Import("WalkingDead_character_Img.png");`

`P3::Ang(2, 6);`

`P3::WindowDisplay();`

`sf::RenderWindow(sf::VideoMode(512, 512), "Window", sf::Style:Close | sf::Style:Resize);`

`sf::Texture CharacterTexture;`

`CharacterTexture.loadfromFile(Import);`

`player.setTexture(&CharcaterTexture);`

