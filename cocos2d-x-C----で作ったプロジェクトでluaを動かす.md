# cocos2d-x C++で作ったプロジェクトでluaを動かす
cocos2d-xで簡単なレベルデザインとかレイアウトなんかでスクリプト言語が使いたい、ってなったので、luaを使うメモ。

***

## iOSでluaが動くようにする
  
### lua-bindingsの追加
cocos2d-xのサイトでDLしてきたcocos2d-xのフォルダから、cocos/scripting/lua-bindingsをプロジェクトのcocos2d/cocos/scriptingにコピーしてきます。

### external/luaの追加
cocos2d-xのサイトでDLしてきたcocos2d-xのフォルダから、external/luaをプロジェクトのcocos2d/externalにコピーしてきます。

### cocos2d_lua_bindings.xcodeprojの追加
プロジェクトのcocos2d/cocos/scripting/lua-bindings/proj.ios_mac/cocos2d_lua_bindings.xcodeprojをXcodeプロジェクトにドラッグ&ドロップで追加します。

### libluacocos2d iOSの追加
プロジェクトのBuild Phasesから、Target Dependencies, Link Binary With Librariesのそれぞれにlibluacocos2d iOSを追加します。

### Search Pathへ追加
プロジェクトのBuild Settingsから、Header Search Pathsに
$(SRCROOT)/../cocos2d/external/lua
$(SRCROOT)/../cocos2d/cocos/scripting/lua-bindings/manual
の２つを追加します。

### 動作確認
```
HelloWorldScene.cpp

#include "CCLuaEngine.h"
#include "lua_module_register.h"
 
void HelloWorldScene::someMethod()
{
        auto engine = LuaEngine::getInstance();
        ScriptEngineManager::getInstance()->setScriptEngine(engine);
        engine->executeScriptFile("test.lua");
        lua_State* L = engine->getLuaStack()->getLuaState();
        lua_getglobal(L, "add");
        lua_pushinteger(L, 1);
        lua_pushinteger(L, 2);
        if (lua_pcall(L, 2, 1, 0)) {
            CCLOG("error=%s", lua_tostring(L, lua_gettop(L)));
        } else {
            CCLOG("return=%td", lua_tointeger(L, lua_gettop(L)));
        }
}

test.lua
function add (x, y)
    return x + y
end
```

## Androidで動かす
### Android.mkを編集
LOCAL_STATIC_LIBRARIES += cocos2d_lua_staticと$(call import-module,scripting/lua-bindings/proj.android)を追加します。

```
LOCAL_PATH := $(call my-dir)
 
include $(CLEAR_VARS)
 
$(call import-add-path,$(LOCAL_PATH)/../../../cocos2d)
$(call import-add-path,$(LOCAL_PATH)/../../../cocos2d/external)
$(call import-add-path,$(LOCAL_PATH)/../../../cocos2d/cocos)
$(call import-add-path,$(LOCAL_PATH)/../../../cocos2d/cocos/audio/include)
 
LOCAL_MODULE := MyGame_shared
 
LOCAL_MODULE_FILENAME := libMyGame
 
LOCAL_SRC_FILES := hellocpp/main.cpp 
                   ../../../Classes/AppDelegate.cpp 
                   ../../../Classes/HelloWorldScene.cpp
 
LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../../Classes
 
# _COCOS_HEADER_ANDROID_BEGIN
# _COCOS_HEADER_ANDROID_END
 
 
LOCAL_STATIC_LIBRARIES := cocos2dx_static
LOCAL_STATIC_LIBRARIES += cocos2d_lua_static # 追加
 
# _COCOS_LIB_ANDROID_BEGIN
# _COCOS_LIB_ANDROID_END
 
include $(BUILD_SHARED_LIBRARY)
 
$(call import-module,.)
$(call import-module,scripting/lua-bindings/proj.android) # 追加
 
# _COCOS_LIB_IMPORT_ANDROID_BEGIN
# _COCOS_LIB_IMPORT_ANDROID_END
```