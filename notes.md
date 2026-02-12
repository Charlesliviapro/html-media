# HTML Media Elements - Notes on Compatibility and Captions

This document provides comprehensive information about HTML media elements, browser compatibility, and best practices for implementing captions and accessibility features.

## Audio Element (`<audio>`)

### Browser Compatibility

The `<audio>` element is supported in all modern browsers, but format support varies:

| Format | Chrome | Firefox | Safari | Edge | Opera |
|--------|--------|---------|--------|------|-------|
| MP3    | ✓      | ✓       | ✓      | ✓    | ✓     |
| WAV    | ✓      | ✓       | ✓      | ✓    | ✓     |
| OGG    | ✓      | ✓       | ✗      | ✓    | ✓     |
| WebM   | ✓      | ✓       | ✗      | ✓    | ✓     |
| AAC    | ✓      | ✓       | ✓      | ✓    | ✓     |

### Best Practices for Audio

1. **Multiple Sources**: Always provide multiple source formats for maximum compatibility
   ```html
   <audio controls>
       <source src="audio.mp3" type="audio/mpeg">
       <source src="audio.ogg" type="audio/ogg">
   </audio>
   ```

2. **Recommended Format Strategy**:
   - Primary: MP3 (universal support)
   - Secondary: OGG or WebM (open formats, good compression)

3. **Key Attributes**:
   - `controls` - Shows playback controls
   - `autoplay` - Auto-plays when loaded (requires `muted` in most browsers)
   - `loop` - Repeats the audio
   - `preload` - none | metadata | auto (controls pre-loading behavior)
   - `muted` - Starts muted

## Video Element (`<video>`)

### Browser Compatibility

| Format     | Codec      | Chrome | Firefox | Safari | Edge | Opera |
|------------|------------|--------|---------|--------|------|-------|
| MP4        | H.264      | ✓      | ✓       | ✓      | ✓    | ✓     |
| WebM       | VP8/VP9    | ✓      | ✓       | ✗      | ✓    | ✓     |
| OGG        | Theora     | ✓      | ✓       | ✗      | ✗    | ✓     |

### Best Practices for Video

1. **Multiple Sources**: Essential for cross-browser compatibility
   ```html
   <video controls poster="poster.jpg">
       <source src="video.mp4" type="video/mp4">
       <source src="video.webm" type="video/webm">
   </video>
   ```

2. **Recommended Format Strategy**:
   - Primary: MP4 with H.264 codec (universal support)
   - Secondary: WebM with VP9 codec (better compression, open format)

3. **Poster Images**:
   - Always include a `poster` attribute for better user experience
   - The poster appears before the video loads and after it ends
   - Recommended size: Same dimensions as video

4. **Key Attributes**:
   - `controls` - Shows playback controls
   - `poster` - Image shown before playback
   - `width` and `height` - Specify dimensions (prevents layout shift)
   - `autoplay` - Auto-plays (requires `muted` for most browsers)
   - `loop` - Repeats the video
   - `muted` - Starts muted
   - `preload` - none | metadata | auto
   - `playsinline` - Plays inline on mobile devices (iOS)

## Captions and Tracks

### WebVTT Format

Captions use the WebVTT (Web Video Text Tracks) format (.vtt files).

Example VTT file structure:
```
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to our video tutorial.

00:00:03.500 --> 00:00:07.000
Today we'll learn about HTML media elements.

00:00:07.500 --> 00:00:11.000
Let's get started!
```

### Track Element Types

The `<track>` element supports five different kinds:

1. **captions** - Transcription and translation of dialogue, sound effects, and relevant audio information
   - Designed for deaf or hard-of-hearing users
   - Includes non-speech information (e.g., [music playing], [door slams])

2. **subtitles** - Translation of dialogue only
   - For users who can hear but don't understand the language
   - Does not include sound effects or other audio descriptions

3. **descriptions** - Audio descriptions of visual content
   - For blind or visually impaired users
   - Describes important visual information not conveyed through audio

4. **chapters** - Chapter titles for navigation
   - Helps users navigate through different sections of media

5. **metadata** - Content metadata
   - Not visible to users
   - Used by scripts for enhanced functionality

### Implementing Tracks

```html
<video controls>
    <source src="video.mp4" type="video/mp4">
    <track kind="captions" src="captions-en.vtt" srclang="en" label="English" default>
    <track kind="captions" src="captions-es.vtt" srclang="es" label="Español">
    <track kind="descriptions" src="descriptions.vtt" srclang="en" label="Audio Descriptions">
    <track kind="chapters" src="chapters.vtt" srclang="en" label="Chapters">
</video>
```

### Track Attributes

- `kind` - Type of track (captions, subtitles, descriptions, chapters, metadata)
- `src` - URL to the track file (.vtt)
- `srclang` - Language of the track (e.g., "en", "es", "fr")
- `label` - User-readable title shown in the captions menu
- `default` - Indicates the default track to enable

### Browser Support for Tracks

| Browser  | VTT Support | Track Element |
|----------|-------------|---------------|
| Chrome   | ✓           | ✓             |
| Firefox  | ✓           | ✓             |
| Safari   | ✓           | ✓             |
| Edge     | ✓           | ✓             |
| Opera    | ✓           | ✓             |

All modern browsers support WebVTT and the track element.

## Picture Element (`<picture>`)

### Browser Compatibility

The `<picture>` element is supported in all modern browsers:
- Chrome 38+
- Firefox 38+
- Safari 9.1+
- Edge 13+
- Opera 25+

For older browsers, the fallback `<img>` element is used.

### Image Format Support

| Format | Chrome | Firefox | Safari | Edge  | Benefits |
|--------|--------|---------|--------|-------|----------|
| AVIF   | 85+    | 93+     | 16+    | 121+  | Best compression (~50% smaller than JPEG) |
| WebP   | ✓      | ✓       | 14+    | ✓     | 25-35% smaller than JPEG |
| JPEG   | ✓      | ✓       | ✓      | ✓     | Universal support |
| PNG    | ✓      | ✓       | ✓      | ✓     | Universal, transparency support |

### Use Cases for Picture Element

1. **Format Selection**: Serve modern formats with fallbacks
2. **Responsive Images**: Different sizes for different viewports
3. **Art Direction**: Different crops or images for different contexts
4. **Pixel Density**: Serve higher resolution for retina displays

### Best Practices for Picture

```html
<picture>
    <!-- Modern format for modern browsers -->
    <source type="image/avif" srcset="image.avif">
    <source type="image/webp" srcset="image.webp">
    
    <!-- Responsive breakpoints -->
    <source media="(min-width: 1024px)" srcset="image-large.jpg">
    <source media="(min-width: 768px)" srcset="image-medium.jpg">
    
    <!-- Fallback for all browsers -->
    <img src="image-small.jpg" alt="Descriptive alt text">
</picture>
```

## Accessibility Best Practices

### For All Media Elements

1. **Always provide fallback content** between opening and closing tags
2. **Use descriptive alternative text** for images
3. **Provide transcripts** for audio-only content
4. **Include captions** for video content
5. **Test with keyboard navigation** (Tab, Space, Arrow keys)
6. **Ensure sufficient color contrast** for custom controls

### WCAG 2.1 Guidelines

- **Level A**: Provide captions for pre-recorded audio in video
- **Level AA**: Provide captions for live video
- **Level AAA**: Provide sign language interpretation and extended audio descriptions

### Caption Best Practices

1. **Timing**: Captions should appear in sync with audio
2. **Duration**: Display long enough to be read (typically 1-7 seconds)
3. **Position**: Don't obscure important visual content
4. **Speaker Identification**: Use labels when multiple speakers
5. **Sound Effects**: Include important non-speech audio [music], [applause]
6. **Accuracy**: Transcribe verbatim, with minor edits for readability

## Performance Optimization

### Video Optimization

1. **Use appropriate codecs**: H.264 for compatibility, VP9/AV1 for efficiency
2. **Compress videos**: Balance quality and file size
3. **Implement lazy loading**: Use `loading="lazy"` for below-fold videos
4. **Use preload wisely**: `preload="none"` for background videos
5. **Optimize poster images**: Compress to reduce initial page load

### Image Optimization (Picture Element)

1. **Serve modern formats**: Use AVIF and WebP before JPEG
2. **Responsive images**: Serve appropriately sized images
3. **Lazy loading**: Use `loading="lazy"` attribute
4. **Proper dimensions**: Specify width and height to prevent layout shift
5. **Compress images**: Use tools like ImageOptim, Squoosh

## Common Issues and Solutions

### Autoplay Issues

**Problem**: Videos don't autoplay
**Solution**: Add `muted` attribute for autoplay to work in most browsers
```html
<video autoplay muted>
```

### Mobile Playback

**Problem**: Video opens in fullscreen on iOS
**Solution**: Add `playsinline` attribute
```html
<video controls playsinline>
```

### CORS Issues

**Problem**: Tracks or sources from different domains don't load
**Solution**: Ensure proper CORS headers on the server
```
Access-Control-Allow-Origin: *
```

### Format Selection

**Problem**: Unsure which format to use
**Solution**: Use this priority:
- Audio: MP3 first, then OGG/WebM
- Video: MP4 (H.264) first, then WebM (VP9)
- Images: AVIF, then WebP, then JPEG/PNG

## Resources

- [MDN Web Docs - HTML Audio Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio)
- [MDN Web Docs - HTML Video Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
- [MDN Web Docs - HTML Picture Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
- [WebVTT Standard](https://www.w3.org/TR/webvtt1/)
- [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/WCAG21/quickref/)
- [Can I Use - Browser Support Tables](https://caniuse.com/)

## Summary

- Always provide **multiple source formats** for maximum compatibility
- Include **captions/subtitles** for accessibility
- Use **poster images** for video elements
- Implement **responsive images** with the picture element
- Follow **accessibility best practices** (WCAG guidelines)
- **Optimize media files** for performance
- Test across **different browsers and devices**
