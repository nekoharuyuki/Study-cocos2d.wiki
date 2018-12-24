# cocos2d-x C++で作ったプロジェクトでluaを動かす
cocos2d-xで簡単なレベルデザインとかレイアウトなんかでスクリプト言語が使いたい、ってなったので、luaを使うメモ。

***

## iOSでluaが動くようにする
  
### 1. lua-bindingsの追加
cocos2d-xのサイトでDLしてきたcocos2d-xのフォルダから、`cocos/scripting/lua-bindings`をプロジェクトの`cocos2d/cocos/scripting`にコピーしてきます。

### 2. external/luaの追加
cocos2d-xのサイトでDLしてきたcocos2d-xのフォルダから、`external/lua`をプロジェクトの`cocos2d/external`にコピーしてきます。

### 3. cocos2d_lua_bindings.xcodeprojの追加
プロジェクトの`cocos2d/cocos/scripting/lua-bindings/proj.ios_mac/cocos2d_lua_bindings.xcodeproj`をXcodeプロジェクトにドラッグ&ドロップで追加します。

### 4. libluacocos2d iOSの追加
プロジェクトの**Build Phases**から、**Target Dependencies**, **Link Binary With Libraries**のそれぞれに`libluacocos2d iOS`を追加します。

### 5. Search Pathへ追加
プロジェクトの**Build Settings**から、**Header Search Paths**に
```
$(SRCROOT)/../cocos2d/external/lua
$(SRCROOT)/../cocos2d/cocos/scripting/lua-bindings/manual
```
の２つを追加します。

***

## Androidで動かす
### 1. Android.mkを編集
`LOCAL_STATIC_LIBRARIES += cocos2d_lua_static`と`$(call import-module,scripting/lua-bindings/proj.android)`を追加します。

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

***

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