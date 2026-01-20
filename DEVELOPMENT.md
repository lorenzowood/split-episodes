# Development Notes

## Testing Summary

The `split_episodes` script has been tested with:
- PAL DVD rip (720x576, 25fps, MPEG-2 video in MKV container)
- File containing 3 episodes of approximately 10.7 minutes each
- Opening credits of approximately 1 minute at the start of each episode
- Hard cuts between closing ident and next episode's opening credits

### Test Results

The script successfully:
1. Detected exactly 3 episodes with perfectly regular intervals (CV=0.000)
2. Identified episode boundaries within ~4 seconds of actual positions
3. Refined boundaries to frame-accurate cuts using scene detection
4. Split the file cleanly with no stray frames between episodes

### Issues Encountered and Resolved

1. **MPEG-2 signature generation**: ffmpeg's signature filter doesn't create output files when processing MPEG-2 in MKV directly. Resolved by piping through rawvideo format.

2. **Offset correction**: Initial matches corresponded to where the sample appeared in the credits, not the start of credits. Resolved by subtracting the sample's start offset from detected times.

3. **Scene detection timing**: Scene detection reports the timestamp of the frame *after* the cut. Resolved by subtracting one frame duration from detected scene change times.

4. **Bash parsing issues**: Reading pipe-delimited data with `while read` had issues with IFS handling. Resolved by writing to a temporary file and using `sed` for line-by-line extraction.

## Algorithm Details

### Signature Matching

- Uses ffmpeg's MPEG-7 video signature filter
- Generates BagOfWords vectors (243-element binary vectors) for video segments
- Compares using cosine similarity with threshold 0.75
- Clusters nearby matches (within 30 seconds) to avoid counting the same occurrence multiple times

### Sample Selection

Samples are scored by:
1. Coefficient of variation (CV) of intervals between matches - lower is better
2. Penalty for episode lengths outside 5-20 minute range
3. Penalty for too many matches (suggests false positives)

### Scene Detection

- Uses ffmpeg's `select='gt(scene,0.3)'` filter
- Searches ±3 seconds around each approximate boundary
- Snaps to nearest scene change
- Subtracts one frame to end on last frame before cut

## Key Parameters

| Parameter | Default | Purpose |
|-----------|---------|---------|
| n_samples | 10 | Number of samples from opening |
| duration | 10s | Length of each sample |
| spacing | 2s | Gap between sample starts |
| match_threshold | 0.75 | Cosine similarity threshold |
| cluster_gap | 30s | Max gap for clustering matches |
| scene_threshold | 0.3 | Scene change detection threshold |
| scene_window | 3s | Search window each side of boundary |

## Future Work

See README.md for potential improvements. Priority candidates:
1. Tuneable scene detection threshold (some content may need adjustment)
2. Black frame detection as fallback for soft transitions
3. Unified command that tries chapters first, then signature detection
