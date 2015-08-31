```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>greeting</key>
	<string>Hello World</string>
	<key>name</key>
	<string>cocos</string>
</dict>
</plist>

{
    "name" : "cocos",
    "profile" : {
        "age" : 17,
        "des" : "A cross platform game engine"
    }
}

auto s = "{ \"say\" : \"Hello World\" }";
    rapidjson::Document d;
    d.Parse<rapidjson::ParseFlag::kParseDefaultFlags>(s);
    
    rapidjson::Value& content = d["say"];
    CCLOG("say %s", content.GetString());
    
    rapidjson::StringBuffer str;
    rapidjson::Writer<rapidjson::StringBuffer> writer(str);
    
    writer.StartObject();
    writer.Key("say");
    writer.String("Hello World");
    writer.Key("array");
    writer.StartArray();
    for (int i = 0; i < 20; i++) {
        writer.Int(i);
    }
    writer.EndArray();
    writer.EndObject();
    
    auto f = path + "test.json";
    auto f_content = FileUtils::getInstance()->getStringFromFile(f);
    
    d.Parse<rapidjson::ParseFlag::kParseDefaultFlags>(f_content.c_str());
    rapidjson::Value& des = d["profile"]["des"];
    CCLOG("Cocos is %s", des.GetString());


{"say":"Hello World","array":[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19]}
```