The runtime can be broken down into the following steps:

- Initialize the Vulkan context

- Initialize the OS window Context

- Prepare the scene resources

- Initialize service threads

- Render Loop

### Initialize Vulkan Context                                                                              
                                                                                                       
Create the Vulkan Instance by specifying:                                                            
- Application Name                                                                                    
- Vulkan API Version                                                                                  
- Required Vulkan Extensions for the application                                                      
                                                                                                       
Setup the GPU:
```                                                                                       
              ┌──────────────────────┐                                                                 
              │Vulkan Physical Device│                   Find a Vulkan compatible device on the system 
              └──────────┬───────────┘                                                                 
         ┌───────────────┼────────────────────┐          Find all available Queue Families             
         │               │                    │             and their associated queues--              
 ┌───────┴──────┐ ┌──────┴───────┐     ┌──────┴───────┐                                                
 │Queue Family 0│ │Queue Family 1│ ... │Queue Family N│  Every vulkan device has 1-N queue families    
 └──────┬───────┘ └──────┬───────┘     └──────┬───────┘  A 'queue family' is a group of queues that all share the same properties
        │                │                    │                              
 ┌──────┴───────┐ ┌──────┴───────┐     ┌──────┴───────┐                                                
 │graphics      │ │compute       │     │GRAPHICS      │  - Graphics Processing                         
 │compute       │ │transfer      │     │COMPUTE       │  - General Purpose Compute                     
 │transfer      │ │sparse binding│     │TRANSFER      │  - async CPU-GPU memory transfers              
 │sparse binding│ └──────┬───────┘     │SPARSE_BINDING│  - sparse memory bindings                      
 └──────┬───────┘        │             │PROTECTED     │  - secure transfers (think DRM)                
        │                │             │VIDEO_DECODE  │  - decode bitstreams into images               
    ┌───┴────┐           │             │VIDEO_ENCODE  │  - encode an image into bitstreams             
    │        │           │             │OPTICAL_FLOW  │  - computer vision operations                  
┌───┴───┐┌───┴───┐   ┌───┴───┐         └───────┬──────┘                                                
│Queue 0││Queue 1│   │Queue 0│                 │          Every queue family 1-N queues                
└───────┘└───────┘   └───────┘                 │                                                       
                                      ┌────────┼───────────┐                                           
                                      │        │           │                                           
                                  ┌───┴───┐┌───┴───┐   ┌───┴───┐                                       
                                  │Queue 0││Queue 1│...│Queue N│                                       
                                  └───────┘└───────┘   └───────┘                                       
```                                                                                                       
These properties are queried and stored in `gpu.vulkanDevice.queueFamilyProperties`                    