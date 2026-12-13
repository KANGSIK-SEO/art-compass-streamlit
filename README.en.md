# Art Compass

A Streamlit classroom prototype that recommends artworks and the museums that hold them, based on a natural-language description of the desired color, mood, and subject of a painting.

## Running

```bash
cd "/Users/kangsikseo/Desktop/비전수업/art_museum_streamlit"
streamlit run app.py
```

The current version reproduces the CLIP/BLIP/RRF flow using lightweight tag/caption scoring. Later, the search function alone can be swapped out for real CLIP embeddings, BLIP captions, and a ChromaDB collection.
