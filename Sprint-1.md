## Goals

Sprint 1 will consist of weeks 6 and 7. During this sprint, development will focus on the basketball prototype. Specifically this will include
* A ball base that will contain mechanics that both balls share.
* The basketball
* A pickup function that allows the player to pick up, drop and throw the ball
* A basketball environment
* Ball physics so it bounces around

## Development

I began by creating a ball that would become my base for both the basktetball and dodgeball. I started by simulating physics on the ball and creating blueprints in FirstPersonCharacter to allow the player to pick up, drop, and throw the ball. 

https://github.com/user-attachments/assets/3667fda8-512e-468a-bc67-cd01aaa546ef

https://github.com/user-attachments/assets/19d60bc2-69fe-445e-9f4f-57f0509e3957

Using physics on the ball was easy, as it was simply ticking the simulate physics box. I expect the actual challenge with this will be making it behave differently under ability effects. The basketball will use a free imported model, but right now it is just a coloured sphere as a placeholder. The environment will also be an imported model. I have already tried to do this by downloading Sketchfab's Unreal plugin and importing directly into the engine. This would be fine if the model did not include a basketball already. I did not realise this would be a problem because I thought I could just delete or turn it into the basketball blueprint, forgetting that the model would be imported as one whole object. It also behaves weirdly when I try to resize it. I will be looking at some more models and ways to import them and pick the one that will best suit this project.

Currently I am using the base first character model Unreal loads with. I deleted the gun props off of the character model, but I have not changed the hand animation yet. I went ahead and deleted the gun related blueprints I could find in the player base as well, but I will be doing another check soon to make sure I have not missed anything. 


