For Modular Usage the Engine is split into modular Libraries

* SimplexCore
   * Basic Application classes
   * Interfaces/abstract classes for other Libraries - still not sure what goes here
   * Configuration classes
   * Resource Loading System
* SimplexGL
  * Wrapper classes for Shaders,Programms aso
  * Material System
  * Windowing System - hard to seperate to somewhere else usually
  * Rendering Pipeline
* SimplexBVT
  * Basic Behavior Tree System classes meaning root node and node base class - See BVT System addon for unity
  * Basic composition classes, speaking in Unreal terms: Selector(techn. OR),Sequencer(techn. AND),simple parallel
* SimplexEntity
  *  ehm....Don't know yet
* SimplexGui
  * Layout System
  * Basic Controlls
  * Font Management
* SimplexNet
  * Socket system
  * Messaging System