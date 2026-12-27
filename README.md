# Intelligent search animation

Six graph searches running side by side as a living poster, drawn in rough, overprinted ink.

**[Open it](https://back2sqr1.github.io/intelligent-search-animation/)**

![Six panels in flat colours, each showing a different graph search in progress](preview.jpg)

Each panel runs a real search on a freshly generated graph:

| Panel | What to watch |
|---|---|
| Uniform-cost | Ink creeps out from one node like a river system, then the farthest routes surge through it |
| Depth-first | One thread coils until it is trapped, then backs out |
| A* | Expanded nodes sight along a line to the goal, steering around the discs |
| Iterative deepening | A sweep draws the tree, forgets it, and goes one ring deeper |
| Bidirectional | Two blooms grow until they touch |
| Cost contours | Rings of equal cost bend through uneven ground |

## Controls

- **Click** a panel to restart its search from that point
- **Double-click** a panel, or press **1** to **6**, to fill the page with it; repeat or press **Esc** to go back
- The first click also starts the music
- **Space** pauses the drawing and the music

With reduced motion turned on in your system settings, the page shows a still picture.

## Music

The page plays “Homesickness” by Emahoy Tsegué-Maryam Guèbrou, from *Éthiopiques, Vol. 21*, through [Spotify's](https://open.spotify.com/track/5VWm9OgwSJYcfE8lj2j2TM) embedded player. The recording is not part of this repository. Visitors who are not signed in to Spotify may hear only a short preview.

## How it works

Everything is in `index.html`: plain JavaScript, no build step. The only thing it loads from elsewhere is the Spotify player. The searches draw black ink to small canvases. A WebGL shader then prints them as three transparent inks, slightly out of register, with grain, wobble and halftone dots.

To run it locally, open `index.html` in a browser.

The searches follow chapter 3 of Russell and Norvig's *Artificial Intelligence: A Modern Approach*.
