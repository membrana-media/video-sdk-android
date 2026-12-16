# Membrana Video SDK for Android

Version 0.8.4.

Membrana Video SDK is a single block in your app's layout: video and video ads. You add a view and
pass your publisher ID. Videos, ads, and settings come from Membrana and change without a release
of your app.

The SDK works with Android Views, from Java and Kotlin.

## What you need

- **`publisherId`** — your publisher ID, issued by Membrana;
- **a CMP** — if you have users in regions where the GDPR applies (see [Consent](#consent-gdpr)).

## Requirements

- `minSdk` 23 or later and `compileSdk` 36 or later;
- for a Kotlin app, Kotlin 2.0 or later; a Java app has no Kotlin requirements;
- Android System WebView on the device. If it is missing or is being updated at that moment, the
  block stays empty and the app keeps working;
- Android 7.1.1 or later on the device for the block to show. On earlier versions the block stays
  empty and the app works as usual.

## Install with Gradle

The library is published on Maven Central. Most projects already include `mavenCentral()` — in
`settings.gradle` under `dependencyResolutionManagement`, or in the root `build.gradle`. If yours does
not, add it there. If your builds go through an internal repository manager, make sure it proxies
Maven Central.

Groovy:

```groovy
implementation 'media.membrana:videosdk:0.8.4'
```

Kotlin DSL:

```kotlin
implementation("media.membrana:videosdk:0.8.4")
```

The SDK brings `kotlin-stdlib` 2.0 and `play-services-ads-identifier` with it. If your app already
has them, Gradle picks the higher of the versions.

**R8 and ProGuard:** there is nothing to add — the rules ship with the library.

## What the SDK adds to your app

To the manifest, the SDK adds the `INTERNET` and `ACCESS_NETWORK_STATE` permissions and, through
`play-services-ads-identifier`, `com.google.android.gms.permission.AD_ID`. Because of the latter,
you need to declare the use of the advertising ID in Play Console; if your app already includes
Google Mobile Ads, it is already declared. The SDK does not request any runtime permissions.

## Block on a screen

The block does not choose its own height: set it to 16:9 of the width. Without a height the block
is zero-sized and will not be visible.

Layout:

```xml
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <TextView
            android:id="@+id/article_text"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" />

        <!-- The height is set in code: 16:9 of the width. -->
        <media.membrana.videosdk.MembranaVideoView
            android:id="@+id/membrana_video"
            android:layout_width="match_parent"
            android:layout_height="0dp" />

    </LinearLayout>
</ScrollView>
```

### Java

```java
import android.app.Activity;
import android.os.Bundle;
import android.view.ViewGroup;

import media.membrana.videosdk.MembranaVideoView;

public class ArticleActivity extends Activity {

    private MembranaVideoView video;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_article);

        video = findViewById(R.id.membrana_video);
        // The height is 16:9 of the screen width: the block does not choose it on its own.
        ViewGroup.LayoutParams lp = video.getLayoutParams();
        lp.height = getResources().getDisplayMetrics().widthPixels * 9 / 16;
        video.setLayoutParams(lp);

        video.load("YOUR_PUBLISHER_ID");
    }

    @Override
    protected void onDestroy() {
        video.release();
        super.onDestroy();
    }
}
```

### Kotlin

```kotlin
import android.app.Activity
import android.os.Bundle
import media.membrana.videosdk.MembranaVideoView

class ArticleActivity : Activity() {

    private lateinit var video: MembranaVideoView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_article)

        video = findViewById(R.id.membrana_video)
        // The height is 16:9 of the screen width: the block does not choose it on its own.
        video.layoutParams = video.layoutParams.apply {
            height = resources.displayMetrics.widthPixels * 9 / 16
        }

        video.load("YOUR_PUBLISHER_ID")
    }

    override fun onDestroy() {
        video.release()
        super.onDestroy()
    }
}
```

Replace `YOUR_PUBLISHER_ID` with your `publisherId`.

- **`load(publisherId)`** — once; a repeated call does nothing. There is nothing else to call: the
  block requests ads on its own when it appears on screen.
- **`release()`** — when the screen is destroyed, like `destroy()` of the Google Mobile Ads `AdView`.
  After it, the view can no longer be used.
- Both methods can be called from any thread.
- **No more than one block per screen.**

## Block in a list

The block is a separate item view type of the `RecyclerView`. The view is created in
`onCreateViewHolder`, `load()` can be called on every bind, and `release()` of all blocks goes into
`onDestroy` of the screen with the list.

### Java

```java
import android.view.View;
import android.view.ViewGroup;
import android.widget.TextView;

import androidx.annotation.NonNull;
import androidx.recyclerview.widget.RecyclerView;

import java.util.ArrayList;
import java.util.List;

import media.membrana.videosdk.MembranaVideoView;

/** A feed of articles; the video block is one of the items. */
public class FeedAdapter extends RecyclerView.Adapter<RecyclerView.ViewHolder> {

    private static final int TYPE_ARTICLE = 0;
    private static final int TYPE_VIDEO = 1;
    private static final int VIDEO_POSITION = 3;

    private final List<String> titles;
    private final List<MembranaVideoView> videos = new ArrayList<>();

    public FeedAdapter(List<String> titles) {
        this.titles = titles;
    }

    @Override
    public int getItemCount() {
        return titles.size() + 1;
    }

    @Override
    public int getItemViewType(int position) {
        return position == VIDEO_POSITION ? TYPE_VIDEO : TYPE_ARTICLE;
    }

    @NonNull
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view;
        if (viewType == TYPE_VIDEO) {
            MembranaVideoView video = new MembranaVideoView(parent.getContext());
            int width = parent.getResources().getDisplayMetrics().widthPixels;
            video.setLayoutParams(new RecyclerView.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, width * 9 / 16));
            videos.add(video);
            view = video;
        } else {
            view = new TextView(parent.getContext());
        }
        return new RecyclerView.ViewHolder(view) { };
    }

    @Override
    public void onBindViewHolder(@NonNull RecyclerView.ViewHolder holder, int position) {
        if (holder.itemView instanceof MembranaVideoView) {
            // A repeated load() does nothing: the block already has its page.
            ((MembranaVideoView) holder.itemView).load("YOUR_PUBLISHER_ID");
        } else {
            int index = position < VIDEO_POSITION ? position : position - 1;
            ((TextView) holder.itemView).setText(titles.get(index));
        }
    }

    /** Call from onDestroy of the screen with the list. */
    public void release() {
        for (MembranaVideoView video : videos) video.release();
        videos.clear();
    }
}
```

On the screen with the list:

```java
    @Override
    protected void onDestroy() {
        adapter.release();
        super.onDestroy();
    }
```

### Kotlin

```kotlin
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView
import media.membrana.videosdk.MembranaVideoView

/** A feed of articles; the video block is one of the items. */
class FeedAdapter(private val titles: List<String>) : RecyclerView.Adapter<RecyclerView.ViewHolder>() {

    private val videos = mutableListOf<MembranaVideoView>()

    override fun getItemCount() = titles.size + 1

    override fun getItemViewType(position: Int) = if (position == VIDEO_POSITION) TYPE_VIDEO else TYPE_ARTICLE

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        val view: View = if (viewType == TYPE_VIDEO) {
            val width = parent.resources.displayMetrics.widthPixels
            MembranaVideoView(parent.context).also {
                it.layoutParams = RecyclerView.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, width * 9 / 16)
                videos += it
            }
        } else {
            TextView(parent.context)
        }
        return object : RecyclerView.ViewHolder(view) {}
    }

    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        val view = holder.itemView
        if (view is MembranaVideoView) {
            // A repeated load() does nothing: the block already has its page.
            view.load("YOUR_PUBLISHER_ID")
        } else {
            (view as TextView).text = titles[if (position < VIDEO_POSITION) position else position - 1]
        }
    }

    /** Call from onDestroy of the screen with the list. */
    fun release() {
        videos.forEach { it.release() }
        videos.clear()
    }

    private companion object {
        const val TYPE_ARTICLE = 0
        const val TYPE_VIDEO = 1
        const val VIDEO_POSITION = 3
    }
}
```

On the screen with the list:

```kotlin
    override fun onDestroy() {
        adapter.release()
        super.onDestroy()
    }
```

## Consent (GDPR)

The SDK reads consent from the `IABTCF_*` keys in the app's default `SharedPreferences` — any CMP
that follows the IAB TCF standard writes them there. The SDK does not show a consent form of its
own: your CMP shows it.

- **Call your CMP at app start**, before the block appears on screen.
- **If your CMP is Google UMP**, the `com.google.android.gms.ads.APPLICATION_ID` in your manifest
  must be your own AdMob app ID: UMP looks up your consent form by it. With an app ID that is not
  your own — for example, one supplied by another SDK — UMP finds no form and shows nothing.
- **If consent arrives later**, the SDK picks it up on its own and the block starts — there is no
  need to restart the screen.
- While the GDPR applies and there is no consent string, the block is empty and does not request
  ads.

## Block behavior

- **A click on an ad** opens the external browser.
- **Screen rotation.** Whether to lock rotation is up to you. If the activity is recreated on
  rotation, the block loads again and requests ads again.
- **Errors.** Whatever happens to the WebView or the network, the app keeps working and the block
  stays empty; the reason is in a log line. After a failure of the network or of our server, and
  when the system has killed the WebView process, the block loads again on its own.

## Logs

All SDK lines go under the `MembranaSDK` tag:

```
adb logcat -s MembranaSDK
```

When everything is fine, there is a single line:

```
load(publisherId=…), sdk=0.8.4
```

If the block is empty, a warning with the reason appears next to it:

| Line | What it means |
| --- | --- |
| `unknown publisherId — block stays empty` | We have no such `publisherId` — check the value |
| `GDPR applies, no consent string (IABTCF_TCString) — block stays empty until it appears` | The CMP has not responded yet, or the user has not given consent; after the response the block starts on its own |
| `IABTCF_… is not a string (…) — consent not passed` | The CMP wrote the key as something other than a string — check its configuration |
| `WebView unavailable — block stays empty` | The device has no WebView, or it is disabled or being updated |
| `page failed to load: … — will retry when the block is visible or the network is back` | There is no network, or our server did not respond or asked to wait; the block loads on its own when it is on screen again or the network is back |
| `page failed to load: HTTP 4… — block stays empty` | Our server responded with an error — contact us |
| `page failed to load: certificate … — block stays empty` | The device did not accept our server's certificate: `untrusted` — it does not know the authority that issued it, which happens on Android below 7.1.1; `expired`, `not yet valid`, `date invalid` — check the date and time on the device; `host mismatch` — the network substituted the server, for example a Wi-Fi sign-in page |
| `page did not respond (no ready in 10 s) — block stays empty` | The page did not respond — an old WebView or an error on our side; contact us |
| `page came from an unexpected origin: … — block not connected` | The network substituted the address — for example, a Wi-Fi sign-in page |
| `WebView renderer was killed by the system — will retry when the block is visible or the network is back` | The system killed the WebView process — usually to free memory while the app was in the background; the block loads again on its own |
| `WebView renderer crashed — block stays empty` | The WebView crashed |
| `page could not show the block — block stays empty` | An error on our side — contact us |

The SDK version in code is `MembranaVideoSdk.VERSION`.

## Test publisher ID

To check the integration without depending on live ads, load the block with the test `publisherId`:

```
eb3e1209-e6d9-4066-bb15-04ad7455ee1c
```

With it, the block plays a test ad and then a video, in any country. It earns no revenue.

Use the test ID only in debug and test builds: a release with it shows only test ads and earns
nothing. Choose the ID per build type — for example, with a `buildConfigField` — rather than editing
the string before each release.

## How to check your integration

1. Open the screen with the block. The log has the `load(publisherId=…)` line and no warnings.
2. Scroll to the block. With the [test publisherId](#test-publisher-id), a test ad plays and then a
   video. With your own `publisherId`, an ad does not come every time the block is shown — that
   depends on demand.
3. In a region where the GDPR applies, the first launch shows your CMP's form; after the response
   the block starts without restarting the screen.
4. Before the release, send us a test build with your own `publisherId` — we will check the block on
   our side.

## Privacy and Data safety

The SDK uses the device's advertising ID and the user's consent — the `IABTCF_*` keys written by
your CMP.

Data is sent over HTTPS:

- **to Google Ad Manager** — in ad requests: the advertising ID and consent. If the GDPR applies
  and there is no consent, ads are not requested;
- **to Membrana** — statistics on block and ad impressions, with the User-Agent and the country
  derived from the IP address. They contain no advertising ID, no consent status, and no content
  of your app.

What the SDK adds to the manifest is listed in
[What the SDK adds to your app](#what-the-sdk-adds-to-your-app).

Reflect this data in your app's Data safety form on Google Play, together with what Google Mobile
Ads, your CMP, and your own code collect.

## Support

Write to your contact at Membrana. Include the SDK version (`MembranaVideoSdk.VERSION`), the Android
version, the phone model, your `publisherId`, and the `MembranaSDK` log lines.

If a crash stack trace contains `media.membrana.videosdk`, send the whole stack trace and the SDK
version: the names inside the SDK are obfuscated, and we will decode them on our side.

## License

Proprietary. All rights reserved. Use is governed by your agreement with Membrana Media.
