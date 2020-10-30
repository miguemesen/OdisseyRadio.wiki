### All of the bugs can be found in the AzureDevOps project, but here we will mention the most important ones.

### Bug fetching when the scrollbar in the list view had reached the end
The bug couldn't be fixed, there is no immediate way to know when a scrollbar has reached the end. Qt works with signals, slots, and commands, and there is no method that triggers a signal for this specific problem.
The team worked their way around the bush changing the structure of the initial idea. At first, the idea was to recognize when the scrollbar had reached max to load a new page. 

### Bug when trying to play tracks
The bug consisted of that the code for playing a track was correct but there was no event happening that let the track play in a loop. The bug was fixed with an event from the same library SDL2.