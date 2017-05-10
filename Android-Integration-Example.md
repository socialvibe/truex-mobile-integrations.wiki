```java
package com.truex.demoapp;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.ViewGroup;
import android.view.Window;
import android.view.WindowManager;

import com.truex.adrenderer.TruexAdRenderer;
import com.truex.adrenderer.TruexAdRendererConstants;
import com.truex.adrenderer.IEventHandler;

import org.json.JSONException;
import org.json.JSONObject;

import java.util.Map;

public class MainActivity extends AppCompatActivity {

    private static final String CLASSTAG = "TruexDEMO";
    private TruexAdRenderer ar;
    ViewGroup vg;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        requestWindowFeature(Window.FEATURE_NO_TITLE);
        getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        setContentView(R.layout.activity_main);
        this.ar = new TruexAdRenderer(this.getApplicationContext());
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d(CLASSTAG, "onStart");
        this.vg = (ViewGroup) this.findViewById(R.id.activity_main);
        try {

            // NOTE: This creativeURL, adParameters and slotType should come from Uplynk.
            // This is hard coded as an example only.
            String creativeURL = "http://media.truex.com/container/2.0/fw_renderers/choicecard-foxnow.js";
            JSONObject adParams = new JSONObject("{\"user_id\":\"3e47e82244f7aa7ac3fa60364a7ede8453f3f9fe\",\"placement_hash\":\"40b200758ad4c17150face37a16baf1b153f69af\",\"vast_config_url\":\"http://get.truex.com/40b200758ad4c17150face37a16baf1b153f69af/vast/config?asnw=&flag=%2Bamcb%2Bemcr%2Bslcb%2Bvicb%2Baeti-exvt&fw_key_values=&metr=0&prof=g_as3_truex&ptgt=a&pvrn=&resp=vmap1&slid=fw_truex&ssnw=&vdur=&vprn=\"}\n");
            this.ar = new TruexAdRenderer(this);

            ar.addEventListener(TruexAdRendererConstants.AD_STARTED, this.adStarted);
            ar.addEventListener(TruexAdRendererConstants.AD_COMPLETED, this.adCompleted);
            ar.addEventListener(TruexAdRendererConstants.AD_ERROR, this.adError);
            ar.addEventListener(TruexAdRendererConstants.NO_ADS_AVAILABLE, this.noAds);
            ar.addEventListener(TruexAdRendererConstants.AD_FREE_POD, this.adFree);
            ar.addEventListener(TruexAdRendererConstants.POPUP_WEBSITE, this.popup);
            ar.init(creativeURL, adParams, TruexAdRendererConstants.MIDROLL);
            ar.start(vg);
        } catch (JSONException e) {
            Log.e(CLASSTAG, "JSON ERROR");
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        this.ar.pause();
    }

    @Override
    protected void onResume() {
        super.onResume();
        this.ar.resume();
    }

    private IEventHandler adStarted = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            Log.d(CLASSTAG, "adStarted");
        }
    };

    private IEventHandler adCompleted = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            Log.d(CLASSTAG, "adCompleted");
        }
    };

    private IEventHandler adError = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            Log.d(CLASSTAG, "adError");
        }
    };

    private IEventHandler noAds = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            Log.d(CLASSTAG, "noAds");
        }
    };

    private IEventHandler popup = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            String url = data.get("url");
            Log.d(CLASSTAG, "popup");
            Log.d(CLASSTAG, "url: " + url);
        }
    };

    private IEventHandler adFree = new IEventHandler() {
        @Override
        public void handleEvent(Map<String, ?> data) {
            Log.d(CLASSTAG, "adFree");
        }
    };
}

```
