
<img width="1902" height="1060" alt="milestone1" src="https://github.com/user-attachments/assets/7f37810f-377a-4fb3-9e2e-f761d737fb77" />
Google Doc Devlog link: https://docs.google.com/document/d/17z6uquwB8ypR_hYOMOHmm3_m39oihaV7FsaY1yNoYjs/edit?tab=t.0 

Our goal for this week was to focus on implementing the gameplay loop for our two main puzzle types. In our game, the player scrolls through recipes on a blog and clicks on words to ‘swap’ them. The new sentences formed by this swap change the meaning of the recipe, guiding players towards an ultimate recipe for a ritual. In order to implement this, we broke down our puzzles into mini-sections: pairs and triplets of swappable words. Loezee worked on the ‘swapping’ scripts while Sally worked on the raycasting and ‘projecting’ scripts, which would allow the players to interact with the computer screen and map this to a separate UI canvas. We also planned out all of our recipes  and wrote the first few. In order to properly integrate our work onto the repo, we created created:
One UI guide to keep track of what to assign in the inspector and where (because the hierarchy is pretty complicated)
One raycasting and events guide, since Sally implemented events (and neither of us had used them before)
One recipe log: to keep track of all the recipes we are writing.

During our paired programming session we worked on implementing the guacamole recipe and its word swap. We also had to debug an issue with the 2-word swap script because we discovered that both of the relevant buttons needed have isController (a boolean) set to true. 
We meant for our paired programming session to occur in person, but had a last minute change of plans on Friday (Sally had to go to the UES long story lol) and had to meet virtually over the weekend. The rest of our meetings will be in person!

Recipe Log:

https://docs.google.com/document/d/1zKjnH8TKTerONS-1YmW7K7CVCddiS1F8uAOsdIzb2Mc/edit?usp=sharing

UI Guide (General):

https://docs.google.com/document/d/1lOn_WdpzyBwDkCwFV-iLAZ4YyVDt0kZ45fzh2BsdPLo/edit?usp=sharing

Raycasting and Events Guide:

https://docs.google.com/document/d/158h5VPq5aQpDA_E0DJEErC2zVBl3BzOXpt6cz4fstxw/edit?usp=sharing
