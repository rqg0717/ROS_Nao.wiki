# Overview
The primary mechanism for ROS nodes to exchange data is to send and receive messages. Messages are transmitted on a topic and each topic has a unique name in the ROS network. If a node wants to share information, it will use a publisher to send data to a topic. A node that wants to receive that information will use a subscriber to that same topic. Besides its unique name, each topic also has a message type, which determines the types of messages that are allowed to be transmitted.

+ Use rosinit to initialize ROS in MATLAB and assume that you want to advertise your MATLAB's IP address to the ROS network:
```
%% advertised IP address %%
setenv('ROS_IP',<MATLAB_IP>)

%% Start ROS Core and Global Node %%
rosinit
```


+ Use rostopic list to see available topics in the ROS network. 
```
rostopic list
```
It will list the following ROS topics:
```
/blink/cancel                       
/blink/feedback                     
/blink/goal                         
/blink/result                       
/blink/status                       
/body_pose/cancel                   
/body_pose/feedback                 
/body_pose/goal                     
/body_pose/result                   
/body_pose/status                   
/bumper                             
/cmd_pose                           
/cmd_step                           
/cmd_vel                            
/diagnostics                        
/diagnostics_agg                    
/diagnostics_toplevel_state         
/fade_rgb                           
/foot_contact                       
/imu                                
/joint_angles                       
/joint_angles_action/cancel         
/joint_angles_action/feedback       
/joint_angles_action/goal           
/joint_angles_action/result         
/joint_angles_action/status         
/joint_states                       
/joint_stiffness                    
/joint_stiffness_trajectory/cancel  
/joint_stiffness_trajectory/feedback
/joint_stiffness_trajectory/goal    
/joint_stiffness_trajectory/result  
/joint_stiffness_trajectory/status  
/joint_trajectory/cancel            
/joint_trajectory/feedback          
/joint_trajectory/goal              
/joint_trajectory/result            
/joint_trajectory/status
/nao_camera/camera_info             
/nao_camera/image_raw             
/nao_speech/parameter_descriptions  
/nao_speech/parameter_updates       
/odom                               
/rosout                             
/rosout_agg                         
/run_behavior/cancel                
/run_behavior/feedback              
/run_behavior/goal                  
/run_behavior/result                
/run_behavior/status                
/speech                             
/tactile_touch                      
/tf                                 
/tf_static                          
/word_recognized  
```

+ Publish Messages
Create a publisher that sends ROS string messages to the /speech topic
```
speechpub = rospublisher('/speech', rostype.std_msgs_String);
strMsg = rosmessage(speechpub);
strMsg.Data = 'hello world';
send(speechpub, strMsg);
```

+ Subscribe to messages on a topic
Use rossubscriber to subscribe to a topic, if the topic already exists in the ROS network. For example:
```
imagesub = rossubscriber('/nao_camera/image_raw', rostype.sensor_msgs_Image);

img = imagesub.lastmessage();
```

+ Use rosshutdown to shut down the ROS network in MATLAB. This deletes the global node. It is recommended to use rosshutdown once you are done working with the ROS network.
```
rosshutdown
```