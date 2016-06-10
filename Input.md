HoloLens understands the user's input in the form of Gaze, Gesture, Voice and the clicker.

# Gaze, Cursors and Targeting

Please read the [Gaze documentation](https://developer.microsoft.com/en-us/windows/holographic/gaze) and [Gaze in Unity](https://developer.microsoft.com/en-us/windows/holographic/gaze_in_unity) for understanding the basic concept.

As we gaze around in our real world, there is a lot of information to process like humans, surfaces, objects, lighting etc. When we create mixed reality scenarios and add holograms, we are adding more information to our world. Hence, it becomes super important to give feedback to our users about the important bits of information in our world and perhaps highlight them as needed. 
[Holograms 210 Gaze academy tutorial](https://developer.microsoft.com/en-us/windows/holographic/holograms_210) dives deeper into such concepts.

You can make your holograms cursor aware and your cursor holograms aware. This way you can tie the user's intent with the application's context. For example, if you were making a holographic shopping application, when the user gazes at a holographic table, perhaps you can show a '$' sign with the price of that table or you show the different color options because you know that the user is gazing at it and might be interested in it. Developers and designers can make good cursors and help with these as well.

Please read the [Cursor documentation](https://developer.microsoft.com/en-us/windows/holographic/cursors) for some design guidelines and ways to give feedback to our users.

When we play darts, we know smaller targets are harder to hit. Similar logic applies to holograms and gaze. Users can have some natural head jitters and ambient movements which are not intentional. You can investigate some targeting techniques to help users target better. GazeStabilizer in the HoloToolkit is one example of this technique.

Please read the [Gaze targeting](https://developer.microsoft.com/en-us/windows/holographic/gaze_targeting) section for more information on this.