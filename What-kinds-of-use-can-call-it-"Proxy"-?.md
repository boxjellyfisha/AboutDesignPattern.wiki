---
tags: DD技術讀書會
--- 
>
> # What kinds of use can call it "Proxy" ?   
> 什麼樣的使用是代理人模式呢
>
> [name=Kelly] [time=Fri, Apr 26, 2019] [color=#907bf7]

## 開端
探討這問題前，先從代理人定義下去了解。

### Proxy Pattern in wiki

#### What problems can the Proxy design pattern solve? 
- The access to an object should be controlled.
- Additional functionality should be provided when accessing an object.

*When accessing sensitive objects, for example, it should be possible to check that clients have the needed access rights.*

#### What solution does the Proxy design pattern describe?
Define a separate Proxy object that 
- can be used as substitute for another object (Subject) and
- implements additional functionality to control the access to this subject.

*This enables to work through a Proxy object to perform additional functionality when accessing a subject. For example, to check the access rights of clients accessing a sensitive object.*

簡單結論一下，代理人能控制存取權、並在存取前進行附加的行動。
所以代理人需要能對外進行被代理者的工作，並且在真的使用前進行
附加的行動。

接著歸納出了三大代理類型：
1. Remote proxy 遠端代理：被代理人處在他處，（可能是分散式的系統），他人無法直接接觸，所以創造專門連接的代理人。

2. Virtual proxy 虛擬代理：被代理者由於自身的消費較大，所以先創造出一個虛擬的代理人，處理事前準備。

3. Protection proxy 設限代理：被代理人身份較為敏感，不適合直接開放給他人接觸，所以創造出一個中間代理人，去控管中間的聯繫。

4. Smart reference proxy 聰明指標: 去補足單指標上的不足。

## 案例

### WeakReference in Java

簡單的使用：
```java=
    WeakReference<Context> mContext = new WeakReference<Context>(instanceOfContext);
    mContext.get().doSomething();
```

```java=
public class WeakReference<T> extends Reference<T> {

    public WeakReference(T referent) {
        super(referent);
    }

    public WeakReference(T referent, ReferenceQueue<? super T> q) {
        super(referent, q);
    }

}
```

省略了部分關於 ReferenceQueue 的程式碼
```java=
public abstract class Reference<T> {

    /* -- Constructors -- */

    Reference(T referent) {
        this(referent, null);
    }
    
    /* -- Referent accessor and setters -- */
    public T get() {
        return this.referent;
    }

    public void clear() {
        this.referent = null;
    }

    /* -- Contain -- */
    private T referent; /* Treated specially by GC */
    
    transient private Reference<T> discovered;  /* used by VM */


    /* -- 不討論註冊的部分 使用於 WeakHashMap -- */
    volatile ReferenceQueue<? super T> queue;
    //沒有參照佇列也不會用到 next 永遠是 null
    @SuppressWarnings("rawtypes")
    Reference next;
    // 沒有註冊不會有
    private static Reference<Object> pending = null;

    /* High-priority thread to enqueue pending References
     */
    private static class ReferenceHandler extends Thread { ... }
    ...
}
```

**解決問題：** 讓沒有被強引用的實例能被ＧＣ順利回收。處理了參照的問題，覺得類似於類別 Smart reference proxy
**提問：** 這樣能算得上是代理人嗎？

*延伸閱讀：[弱引用介紹](https://www.jianshu.com/p/a7aaaf1bd7be)*

### Dynamic Proxies in Java

https://segmentfault.com/a/1190000011291179

#### 簡易結構圖
![](https://g0vhackmd.blob.core.windows.net/g0v-hackmd-images/upload_798909954456288ef1970f38a5b93305)

![](https://g0vhackmd.blob.core.windows.net/g0v-hackmd-images/upload_1e56821a8370478a27b3d7600a6683e2)



**解決問題：** 

*延伸閱讀：[動態代理](https://juejin.im/post/5a99048a6fb9a028d5668e62)*
*延伸閱讀：[AOP面向導向程式設計](https://openhome.cc/Gossip/SpringGossip/AOPConcept.html)*


### MediaControllerCompatApi21 in Android
```java=
public static interface Callback {
        public void onSessionDestroyed();
        public void onSessionEvent(String event, Bundle extras);
        public void onPlaybackStateChanged(Object stateObj);
        public void onMetadataChanged(Object metadataObj);
        public void onQueueChanged(List<?> queue);
        public void onQueueTitleChanged(CharSequence title);
        public void onExtrasChanged(Bundle extras);
        public void onAudioInfoChanged(int type, int stream, int control, int max, int current);
    }

    static class CallbackProxy<T extends Callback> extends MediaController.Callback {
        protected final T mCallback;

        public CallbackProxy(T callback) {
            mCallback = callback;
        }

        @Override
        public void onSessionDestroyed() {
            mCallback.onSessionDestroyed();
        }

        @Override
        public void onSessionEvent(String event, Bundle extras) {
            mCallback.onSessionEvent(event, extras);
        }

        @Override
        public void onPlaybackStateChanged(PlaybackState state) {
            mCallback.onPlaybackStateChanged(state);
        }

        @Override
        public void onMetadataChanged(MediaMetadata metadata) {
            mCallback.onMetadataChanged(metadata);
        }

        @Override
        public void onQueueChanged(List<MediaSession.QueueItem> queue) {
            mCallback.onQueueChanged(queue);
        }

        @Override
        public void onQueueTitleChanged(CharSequence title) {
            mCallback.onQueueTitleChanged(title);
        }

        @Override
        public void onExtrasChanged(Bundle extras) {
            mCallback.onExtrasChanged(extras);
        }

        @Override
        public void onAudioInfoChanged(MediaController.PlaybackInfo info){
            mCallback.onAudioInfoChanged(info.getPlaybackType(),
                    PlaybackInfo.getLegacyAudioStream(info), info.getVolumeControl(),
                    info.getMaxVolume(), info.getCurrentVolume());
        }
    }

```

### AccessTokenManager in Facebook SDK
```java=
final class AccessTokenManager {
    static final String TAG = "AccessTokenManager";

    static final String ACTION_CURRENT_ACCESS_TOKEN_CHANGED =
            "com.facebook.sdk.ACTION_CURRENT_ACCESS_TOKEN_CHANGED";
    static final String EXTRA_OLD_ACCESS_TOKEN =
            "com.facebook.sdk.EXTRA_OLD_ACCESS_TOKEN";
    static final String EXTRA_NEW_ACCESS_TOKEN =
            "com.facebook.sdk.EXTRA_NEW_ACCESS_TOKEN";
    static final String SHARED_PREFERENCES_NAME =
            "com.facebook.AccessTokenManager.SharedPreferences";

    // Token extension constants
    private static final int TOKEN_EXTEND_THRESHOLD_SECONDS = 24 * 60 * 60; // 1 day
    private static final int TOKEN_EXTEND_RETRY_SECONDS = 60 * 60; // 1 hour

    private static final String TOKEN_EXTEND_GRAPH_PATH = "oauth/access_token";
    private static final String ME_PERMISSIONS_GRAPH_PATH = "me/permissions";

    private static volatile AccessTokenManager instance;

    private final LocalBroadcastManager localBroadcastManager;
    private final AccessTokenCache accessTokenCache;
    private AccessToken currentAccessToken;
    private AtomicBoolean tokenRefreshInProgress = new AtomicBoolean(false);
    private Date lastAttemptedTokenExtendDate = new Date(0);

    AccessTokenManager(LocalBroadcastManager localBroadcastManager,
                       AccessTokenCache accessTokenCache) {

        Validate.notNull(localBroadcastManager, "localBroadcastManager");
        Validate.notNull(accessTokenCache, "accessTokenCache");

        this.localBroadcastManager = localBroadcastManager;
        this.accessTokenCache = accessTokenCache;
    }

    static AccessTokenManager getInstance() {
        if (instance == null) {
            synchronized (AccessTokenManager.class) {
                if (instance == null) {
                    Context applicationContext = FacebookSdk.getApplicationContext();
                    LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(
                            applicationContext);
                    AccessTokenCache accessTokenCache = new AccessTokenCache();

                    instance = new AccessTokenManager(localBroadcastManager, accessTokenCache);
                }
            }
        }

        return instance;
    }

    AccessToken getCurrentAccessToken() {
        return currentAccessToken;
    }

    boolean loadCurrentAccessToken() {
        AccessToken accessToken = accessTokenCache.load();

        if (accessToken != null) {
            setCurrentAccessToken(accessToken, false);
            return true;
        }

        return false;
    }

    void setCurrentAccessToken(AccessToken currentAccessToken) {
        setCurrentAccessToken(currentAccessToken, true);
    }

    private void setCurrentAccessToken(AccessToken currentAccessToken, boolean saveToCache) {
        AccessToken oldAccessToken = this.currentAccessToken;
        this.currentAccessToken = currentAccessToken;
        tokenRefreshInProgress.set(false);
        this.lastAttemptedTokenExtendDate = new Date(0);

        if (saveToCache) {
            if (currentAccessToken != null) {
                accessTokenCache.save(currentAccessToken);
            } else {
                accessTokenCache.clear();
                Utility.clearFacebookCookies(FacebookSdk.getApplicationContext());
            }
        }

        if (!Utility.areObjectsEqual(oldAccessToken, currentAccessToken)) {
            sendCurrentAccessTokenChangedBroadcast(oldAccessToken, currentAccessToken);
        }
    }

    private void sendCurrentAccessTokenChangedBroadcast(AccessToken oldAccessToken,
        AccessToken currentAccessToken) {
        Intent intent = new Intent(ACTION_CURRENT_ACCESS_TOKEN_CHANGED);

        intent.putExtra(EXTRA_OLD_ACCESS_TOKEN, oldAccessToken);
        intent.putExtra(EXTRA_NEW_ACCESS_TOKEN, currentAccessToken);

        localBroadcastManager.sendBroadcast(intent);
    }

    void extendAccessTokenIfNeeded() {
        if (!shouldExtendAccessToken()) {
            return;
        }
        refreshCurrentAccessToken(null);
    }

    private boolean shouldExtendAccessToken() {
        if (currentAccessToken == null) {
            return false;
        }
        Long now = new Date().getTime();

        return currentAccessToken.getSource().canExtendToken()
                && now - lastAttemptedTokenExtendDate.getTime() > TOKEN_EXTEND_RETRY_SECONDS * 1000
                && now - currentAccessToken.getLastRefresh().getTime() >
                    TOKEN_EXTEND_THRESHOLD_SECONDS * 1000;
    }

    private static GraphRequest createGrantedPermissionsRequest(
            AccessToken accessToken,
            GraphRequest.Callback callback
    ) {
        Bundle parameters = new Bundle();
        return new GraphRequest(
                accessToken,
                ME_PERMISSIONS_GRAPH_PATH,
                parameters,
                HttpMethod.GET,
                callback);
    }

    private static GraphRequest createExtendAccessTokenRequest(
            AccessToken accessToken,
            GraphRequest.Callback callback
    ) {
        Bundle parameters = new Bundle();
        parameters.putString("grant_type", "fb_extend_sso_token");
        return new GraphRequest(
                accessToken,
                TOKEN_EXTEND_GRAPH_PATH,
                parameters,
                HttpMethod.GET,
                callback);
    }

    private static class RefreshResult {
        public String accessToken;
        public int expiresAt;
    }

    void refreshCurrentAccessToken(final AccessToken.AccessTokenRefreshCallback callback) {
        if (Looper.getMainLooper().equals(Looper.myLooper())) {
            refreshCurrentAccessTokenImpl(callback);
        } else {
            Handler mainHandler = new Handler(Looper.getMainLooper());
            mainHandler.post(new Runnable() {
                @Override
                public void run() {
                    refreshCurrentAccessTokenImpl(callback);
                }
            });
        }
    }

    private void refreshCurrentAccessTokenImpl(
            final AccessToken.AccessTokenRefreshCallback callback) {
        final AccessToken accessToken = currentAccessToken;
        if (accessToken == null) {
            if (callback != null) {
                callback.OnTokenRefreshFailed(
                        new FacebookException("No current access token to refresh"));
            }
            return;
        }
        if (!tokenRefreshInProgress.compareAndSet(false, true)) {
            if (callback != null) {
                callback.OnTokenRefreshFailed(
                        new FacebookException("Refresh already in progress"));
            }
            return;
        }

        lastAttemptedTokenExtendDate = new Date();

        final Set<String> permissions = new HashSet<>();
        final Set<String> declinedPermissions = new HashSet<>();
        final AtomicBoolean permissionsCallSucceeded = new AtomicBoolean(false);
        final RefreshResult refreshResult = new RefreshResult();

        GraphRequestBatch batch = new GraphRequestBatch(
                createGrantedPermissionsRequest(accessToken, new GraphRequest.Callback() {
                    @Override
                    public void onCompleted(GraphResponse response) {
                        JSONObject result = response.getJSONObject();
                        if (result == null) {
                            return;
                        }
                        JSONArray permissionsArray = result.optJSONArray("data");
                        if (permissionsArray == null) {
                            return;
                        }
                        permissionsCallSucceeded.set(true);
                        for (int i = 0; i < permissionsArray.length(); i++) {
                            JSONObject permissionEntry = permissionsArray.optJSONObject(i);
                            if (permissionEntry == null) {
                                continue;
                            }
                            String permission = permissionEntry.optString("permission");
                            String status = permissionEntry.optString("status");
                            if (!Utility.isNullOrEmpty(permission) &&
                                    !Utility.isNullOrEmpty(status)) {
                                status = status.toLowerCase(Locale.US);
                                if (status.equals("granted")) {
                                    permissions.add(permission);
                                } else if (status.equals("declined")) {
                                    declinedPermissions.add(permission);
                                } else {
                                    Log.w(TAG, "Unexpected status: " + status);
                                }
                            }
                        }
                    }
                }),
                createExtendAccessTokenRequest(accessToken, new GraphRequest.Callback() {
                    @Override
                    public void onCompleted(GraphResponse response) {
                        JSONObject data = response.getJSONObject();
                        if (data == null) {
                            return;
                        }
                        refreshResult.accessToken = data.optString("access_token");
                        refreshResult.expiresAt = data.optInt("expires_at");
                    }
                })
        );

        batch.addCallback(new GraphRequestBatch.Callback() {
            @Override
            public void onBatchCompleted(GraphRequestBatch batch) {
                AccessToken newAccessToken = null;
                try {
                    if (getInstance().getCurrentAccessToken() == null ||
                            getInstance().getCurrentAccessToken().getUserId()
                                    != accessToken.getUserId()) {
                        if (callback != null) {
                            callback.OnTokenRefreshFailed(
                                    new FacebookException("No current access token to refresh"));
                        }
                        return;
                    }
                    if (permissionsCallSucceeded.get() == false &&
                            refreshResult.accessToken == null &&
                            refreshResult.expiresAt == 0) {
                        if (callback != null) {
                            callback.OnTokenRefreshFailed(
                                    new FacebookException("Failed to refresh access token"));
                        }
                        return;
                    }
                    newAccessToken = new AccessToken(
                            refreshResult.accessToken != null ? refreshResult.accessToken :
                                    accessToken.getToken(),
                            accessToken.getApplicationId(),
                            accessToken.getUserId(),
                            permissionsCallSucceeded.get()
                                    ? permissions : accessToken.getPermissions(),
                            permissionsCallSucceeded.get()
                                    ? declinedPermissions : accessToken.getDeclinedPermissions(),
                            accessToken.getSource(),
                            refreshResult.expiresAt != 0
                                    ? new Date(refreshResult.expiresAt * 1000l)
                                    : accessToken.getExpires(),
                            new Date()
                    );
                    getInstance().setCurrentAccessToken(newAccessToken);
                } finally {
                    tokenRefreshInProgress.set(false);
                    if (callback != null && newAccessToken != null) {
                        callback.OnTokenRefreshed(newAccessToken);
                    }
                }
            }
        });
        batch.executeAsync();
    }
}
```

## 最後
？？？