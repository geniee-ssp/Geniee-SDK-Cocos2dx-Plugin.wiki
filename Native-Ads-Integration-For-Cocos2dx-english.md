## Native Ads Integration For Android

Native Ads are a component-based ad format that allow publisher to display the customized ads on the application, how layouts headlines and call to action button. By choosing colors, image size and fonts etc for your application, you are able to display natural, well matched advertisement that can give better user experience. Ad impressions, ad clicks tracking, processing Advertising SDK.
Cocos2dxNativeAdSDK maps AndroidNativeAdSDK.

## Support OS
- I only support Android.

## Preparing to implement Cocos2dx native ads
[Cocos2dx native ad implementation](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Native-Ads-Integration-For-Android-English)

## Class and Interface
Android native ad delivery, use the following class.  
- CCGNNativeAdRequest : Class to Request Native Ad with asynchronous
- CCGNNativeAd : Class to provide information of Native Ad
- CCGNNativeAdRequestDelegate : Interface to receive loading event of Native Ad
- jp_co_geniee_sdk_ads_nativead_GNNativeAdActivityBridge : A class that mediates native ad's android callback

## Initialize SDK  
Initialize SDK with the global App.

1. Initialize SDK with the global  
    (Ex：Initialization when Application is started.)
    ```cpp
    GNSAdSDK::CCGNNativeAdRequest::initialize("YOUR_SSP_APP_ID");
    ```
## Initialization of SDK when acquiring multiple  
Initialize SDK with the global App.

1. Initialize SDK with comma-separated parameters.
    (Ex：Initialization when Application is started.)
    ```cpp
    GNSAdSDK::CCGNNativeAdRequest::initialize("YOUR_SSP_APP_ID,YOUR_SSP_APP_ID2");
    ```

## Set Up Native Ads

1. `CCGNNativeAd`,` CCGNNativeAdRequest` will be imported.
    ```cpp
    #include "CCGNNativeAd.h"
    #include "CCGNNativeAdRequest.h"
    ```

2. Implement the `CCGNNativeAdRequestDelegate` interface.
    ```cpp
    class HelloWorld : public cocos2d::Scene, CCGNNativeAdRequestDelegate {
    }
    ```

3. Initialize an instance of `CCGNNativeAdRequest`.
  - Initialization API
    ```
    GNSAdSDK::CCGNNativeAdRequest::initialize(const char* zoneId);
    ```
  - Examples of using initialization API
    ```
    GNSAdSDK::CCGNNativeAdRequest::initialize("YOUR_SSP_APP_ID");
    ```  
    `YOUR_SSP_APP_ID` ​​sets the management ID of the frame within Geniee.

4. Set Implementation class of `CCGNNativeAdRequestDelegate` interface  

Native ad load event, you will be notified by the implementation class via the interface.  
Set the implementation variables of `CCGNNativeAdRequestDelegate` interface. 
    ```cpp
    GNSAdSDK::CCGNNativeAdRequest::setDelegate(this);
    ```

5. Load NativeAds  
    ```cpp
    GNSAdSDK::CCGNNativeAdRequest::loadAds();
    ```

6. Implement `CCGNNativeAdRequestDelegate` interface  
Implement CallBack function of `CCGNNativeAdRequestDelegate` to receive the result of native ad loading event.  
    ```cpp
    virtual void onNativeAdsLoaded(std::vector<GNSAdSDK::CCGNNativeAd*> nativeAds);
    virtual void onNativeAdsFailedToLoad();
    virtual bool onShouldStartInternalBrowserWithClick(const char* url);
    ```

Received native ads `CCGNNativeAd` is return by an array of `nativeAds` arguments.  
Distribution processing of multiple native advertising, done in `CCGNNativeAd` of` zoneID` information.  
The number of elements in the array `nativeAds` :  
    - one : Select one APP_ID when Initialize `CCGNNativeAdRequest`   

- Example for implement HelloworldScene.h：
    ```cpp
    #include "CCGNNativeAd.h"
    #include "CCGNNativeAdRequest.h"
    class HelloWorld : public cocos2d::Scene, CCGNNativeAdRequestDelegate
    {
    public:
        static cocos2d::Scene* createScene();
        virtual bool init();
        // a selector callback
        void menuCloseCallback(cocos2d::Ref* pSender);
        // implement the "static create()" method manually
        CREATE_FUNC(HelloWorld);
        // CCGNNativeAdRequestDelegate callback
        virtual void onNativeAdsLoaded(std::vector<GNSAdSDK::CCGNNativeAd*> nativeAds);
        virtual void onNativeAdsFailedToLoad();
        virtual bool onShouldStartInternalBrowserWithClick(const char* url);
    };
    ```

- Example for implement HelloworldScene.cpp：
    ```cpp
    #include "HelloWorldScene.h"
    USING_NS_CC;
    Scene* HelloWorld::createScene()
    {
        return HelloWorld::create();
    }
    // on "init" you need to initialize your instance
    bool HelloWorld::init()
    {
        if ( !Scene::init() )
        {
            return false;
        }
        GNSAdSDK::CCGNNativeAdRequest::initialize("YOUR_SSP_APP_ID");
        GNSAdSDK::CCGNNativeAdRequest::setDelegate(this);
        GNSAdSDK::CCGNNativeAdRequest::loadAds();
        return true;
    }
    void HelloWorld::onNativeAdsLoaded(std::vector<GNSAdSDK::CCGNNativeAd*> nativeAds) {
        for (GNSAdSDK::CCGNNativeAd* _nativeAd : nativeAds) {
            log("NativeAd zoneID=%s", _nativeAd->zoneID);
            log("NativeAd advertiser=%s", _nativeAd->advertiser);
            log("NativeAd title=%s", _nativeAd->title);
            log("NativeAd description=%s", _nativeAd->description);
            log("NativeAd cta=%s", _nativeAd->cta);
            log("NativeAd icon_aspectRatio=%f", _nativeAd->icon_aspectRatio);
            log("NativeAd icon_url=%s", _nativeAd->icon_url);
            log("NativeAd icon_height=%d", _nativeAd->icon_height);
            log("NativeAd icon_width=%d", _nativeAd->icon_width);
            log("NativeAd screenshots_aspectRatio=%f", _nativeAd->screenshots_aspectRatio);
            log("NativeAd screenshots_url=%s", _nativeAd->screenshots_url);
            log("NativeAd screenshots_height=%d", _nativeAd->screenshots_height);
            log("NativeAd screenshots_width=%d", _nativeAd->screenshots_width);
            log("NativeAd app_appName=%s", _nativeAd->app_appName);
            log("NativeAd app_appid=%s", _nativeAd->app_appid);
            log("NativeAd app_rating=%f", _nativeAd->app_rating);
            log("NativeAd storeURL=%s", _nativeAd->app_storeURL);
            log("NativeAd targetAge=%s", _nativeAd->app_targetAge);
            _nativeAd->onTrackingImpression();
            _nativeAd->onTrackingClick();
        }
        log("NativeAd load success.");
    }
    void HelloWorld::onNativeAdsFailedToLoad() {
        log("NativeAd load fatal.");
    }
    bool HelloWorld::onShouldStartInternalBrowserWithClick(const char* url) {
        log("NativeAd click=%s", url);
        label->setString("NativeAd should start internal browser with click");
        return false;
    }
    ```

## Rendering Native Ad

You need to render Native Ad based on information of received data.  
- Type of information data, refer definition of `CCGNNativeAd` class
- If the information data (const char* type) is not set, it will be `""`
- If the information data (int, double type) is not set, it will be `0`

    |  Information Name       |   Type   |   Content of Information   |
    |-----------------|-------|--------------------------|
    zoneID | const char* | ID for AdZone in Geniee
    advertiser | const char* | Name of client
    title | const char* | Title of feed advertisement
    description | const char* | description of advertisment
    cta | const char* | text for "call to action"
    icon_aspectRatio | double | Aspect ratio of icon image
    icon_url | const char* | URL of icon image
    icon_height | int | heigh of icon image
    icon_width | int | width of icon image
    screenshots_aspectRatio | double | aspect ratio of screenshot
    screenshots_url | const char* | URL of screenshot image
    screenshots_height | int | heigh of screenshot image
    screenshots_width | int | width of screenshot image
    app_appName | const char* | Name of App
    app_appid | const char* | App ID(iOS:number、Android:package)
    app_rating | double | Evaluation of App
    app_storeURL | const char* | URL of App store
    app_targetAge | const char* | Target age of App

## Native ad impressions report

- When the Native Ad is rendered, you can extract the ad impression report.
- For impressions native ads that has been previously reported, can not be reported again.
- You need to request Native Ad again to display new advertisement.

    ```cpp
    nativeAd->onTrackingImpression();
    ```

## Native ad click tracking

- When Native ad is clicked, it will lead to ad landing page in external browser.  

    ```cpp
    nativeAd->onTrackingClick();
    ```

## Landing page screen transition control when it is clicked

Landing page of Ads starts on an external browser by default,  
Implement CallBack function of `CCGNNativeAdRequestDelegate`,  
With URL of landing page it is possible to start in-app browser.  
In addition, by the return value of function, to control the start-up of an external browser.  
If it returns `true`, you will need to request AppSide `landingURL`.  
- false : Start the false external browser.  
- true  : Do not start the true external browser.  

    ```cpp
    virtual bool onShouldStartInternalBrowserWithClick(const char* landingURL)
    ```

    ```cpp
    bool HelloWorld::onShouldStartInternalBrowserWithClick(const char* landingURL) {
        return false;
    }
    ```

## Re-acquisition of native advertising

- To view the new ads, you will need to re-acquire Native advertising.

    ```cpp
   GNSAdSDK::CCGNNativeAdRequest::loadAds();
    ```