# Testing Plan: Android content:// URI Fix (Issue #360)

## Overview

This document describes the testing procedures to verify the fix for issue #360 where content:// URIs caused crashes on Android.

## Test Environment Setup

### Prerequisites
- Android device or emulator with API level 21+
- React Native development environment configured
- Example app from `ReactNativeFastImageExample/` directory

### Build Commands
```bash
# Install dependencies
yarn install

# Build and run Android app
yarn example android

# Or with specific build variants
cd ReactNativeFastImageExample
cd android && ./gradlew assembleDebug && cd ..
npx react-native run-android
```

## Test Cases

### TC-01: Load Image from MediaStore (Gallery)

**Purpose:** Verify content:// URIs from Android MediaStore work correctly.

**Steps:**
1. Open the example app on Android device/emulator
2. Navigate to a screen that loads images from device gallery
3. Select an image from the device's gallery/MediaStore
4. Display the selected image using FastImage

**Expected Results:**
- Image loads successfully without crash
- `onLoad` event fires with correct dimensions
- `onLoadEnd` event fires
- Image displays correctly in the view

**Error Cases to Check:**
- No crash when selecting multiple images
- No crash when switching between images rapidly

### TC-02: Load Image from FileProvider

**Purpose:** Verify content:// URIs from FileProvider work correctly.

**Steps:**
1. Set up a FileProvider in the example app's `AndroidManifest.xml`
2. Share an image file through FileProvider to the app
3. Receive the content:// URI from the intent
4. Display the image using FastImage

**Expected Results:**
- Image loads without crash
- All lifecycle events fire correctly
- Memory is properly managed

### TC-03: Verify Remote URLs Still Work

**Purpose:** Ensure the fix doesn't break existing remote image loading.

**Steps:**
1. Load images from HTTP/HTTPS URLs
2. Test with various image formats (JPG, PNG, GIF, AVIF)
3. Test with custom headers
4. Test different cache controls

**Expected Results:**
- All remote images load correctly
- Progress events fire correctly
- Cache behavior is unchanged
- No performance regression

### TC-04: Verify Local Resource URIs Still Work

**Purpose:** Ensure local resource URIs (android.resource://) still work.

**Steps:**
1. Load images using `require('./image.png')`
2. Load images using `android.resource://` URIs directly
3. Test with drawables from different resource folders

**Expected Results:**
- Local resources load correctly
- No crash or regression
- Cache signatures work as expected

### TC-05: Verify Base64 URIs Still Work

**Purpose:** Ensure data:// URIs still work correctly.

**Steps:**
1. Load images using base64 data URIs
2. Test with various image sizes
3. Test with different image formats

**Expected Results:**
- Base64 images load correctly
- No performance degradation
- No memory leaks with large base64 strings

### TC-06: Verify File URIs Still Work

**Purpose:** Ensure file:// URIs still work correctly.

**Steps:**
1. Load images using `file:///` URIs (from device storage)
2. Test with files from different locations (Downloads, DCIM, etc.)

**Expected Results:**
- File URIs load correctly
- No crash or regression

### TC-07: Preload Functionality with Content URIs

**Purpose:** Verify `FastImage.preload()` works with content:// URIs.

**Steps:**
1. Call `FastImage.preload()` with an array containing content:// URIs
2. Immediately display the preloaded images
3. Verify images load instantly from cache

**Expected Results:**
- `FastImage.preload()` doesn't crash
- Images are cached in memory
- Displaying preloaded images is instant

### TC-08: Cache Control with Content URIs

**Purpose:** Verify cache controls work correctly with content:// URIs.

**Steps:**
1. Load a content:// URI with `cacheOnly` mode
2. Load a content:// URI with `web` mode
3. Load a content:// URI with `immutable` mode (default)

**Expected Results:**
- Cache controls don't crash (even if behavior may vary for local content)
- No unexpected errors

### TC-09: Priority Handling with Content URIs

**Purpose:** Verify priority setting works with content:// URIs.

**Steps:**
1. Load multiple content:// URIs with different priorities
2. Set `priority: FastImage.priority.high` on important images
3. Set `priority: FastImage.priority.low` on background images

**Expected Results:**
- High priority images load first
- No crash with priority settings

### TC-10: Resize Modes with Content URIs

**Purpose:** Verify all resize modes work with content:// URIs.

**Steps:**
1. Test `FastImage.resizeMode.cover`
2. Test `FastImage.resizeMode.contain`
3. Test `FastImage.resizeMode.stretch`
4. Test `FastImage.resizeMode.center`

**Expected Results:**
- All resize modes render correctly
- No visual artifacts or crashes

### TC-11: Error Handling

**Purpose:** Verify proper error handling for invalid content:// URIs.

**Steps:**
1. Create an invalid content:// URI
2. Attempt to load it with FastImage
3. Verify `onError` callback is called

**Expected Results:**
- No crash on invalid URI
- `onError` event fires with appropriate error message
- `onLoadEnd` still fires

### TC-12: Rapid Image Switching

**Purpose:** Stress test content:// URI handling.

**Steps:**
1. Load a series of content:// URIs in rapid succession
2. Switch between images quickly (like a gallery slider)
3. Monitor for crashes or memory issues

**Expected Results:**
- No crashes during rapid switching
- Memory usage remains stable
- Old images are properly released

## Manual Testing Checklist

- [ ] App builds without errors
- [ ] Example app launches on Android device
- [ ] Content URIs from MediaStore load without crash
- [ ] Content URIs from FileProvider load without crash
- [ ] Remote URLs still work
- [ ] Local resources still work
- [ ] Base64 URIs still work
- [ ] File URIs still work
- [ ] Preload function works with content URIs
- [ ] All resize modes work
- [ ] All cache controls don't crash
- [ ] Priority settings work
- [ ] Error handling works correctly
- [ ] Rapid image switching doesn't crash
- [ ] No memory leaks observed
- [ ] GIF animations still work with content URIs

## Automated Testing (If Possible)

### Unit Test Example (for future addition)

```java
@Test
public void testContentUriHandling() {
    Context context = InstrumentationRegistry.getInstrumentation().getContext();
    
    // Create a mock content:// URI
    Uri contentUri = MediaStore.Images.Media.EXTERNAL_CONTENT_URI;
    
    // Verify FastImageSource recognizes content URIs
    assertTrue(FastImageSource.isContentUri(contentUri));
    
    // Verify getSourceForLoad returns Uri object for content URIs
    FastImageSource source = new FastImageSource(context, contentUri.toString());
    assertEquals(Uri.class, source.getSourceForLoad().getClass());
}
```

## Regression Testing

After the fix is merged, ensure these existing tests still pass:

1. Run the full test suite: `yarn test`
2. Run TypeScript checks: `yarn type-check`
3. Run linting: `yarn lint`
4. Build iOS to ensure no cross-platform issues
5. Test on multiple Android API levels (21, 26, 30, 33+)

## Performance Testing

Monitor these metrics during testing:

- Image load times (compare before/after fix)
- Memory usage during image loading
- CPU usage during rapid image switching
- Disk I/O for cache operations

## Known Limitations

1. Content URIs require proper file provider permissions
2. Some content providers may restrict access after app restart
3. Cache behavior may differ from HTTP URLs (expected)

## Rollback Plan

If issues are discovered:

1. Revert the two changed files:
   ```bash
   git revert HEAD -- android/src/main/java/com/dylanvann/fastimage/FastImageSource.java
   git revert HEAD -- android/src/main/java/com/dylanvann/fastimage/FastImageViewModuleImplementation.java
   ```

2. Notify issue reporter of temporary rollback

3. Investigate and fix the discovered issue before re-attempting

## Success Criteria

The fix is considered successful when:

- [ ] All manual test cases pass
- [ ] No crashes reported for content:// URIs
- [ ] No regression in existing functionality
- [ ] Performance is equal or improved
- [ ] Issue #360 can be closed with these changes
