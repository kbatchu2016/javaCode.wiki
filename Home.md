package mypacakage;

import java.io.*;
import java.nio.file.*;
import java.util.*;

import com.jayway.jsonpath.*;

import com.jayway.jsonpath.spi.json.JacksonJsonNodeJsonProvider;
import com.jayway.jsonpath.spi.mapper.JacksonMappingProvider;
import org.json.JSONArray;

import org.json.JSONObject;

import org.json.*;

import com.jayway.jsonpath.Configuration;
import com.jayway.jsonpath.DocumentContext;
import com.jayway.jsonpath.JsonPath;
import com.jayway.jsonpath.spi.json.JacksonJsonNodeJsonProvider;
import com.jayway.jsonpath.spi.mapper.JacksonMappingProvider;


import java.io.*;
import javax.json.*;

public class myPractice {
    public static void main(String[] args) throws Exception {
        System.out.println("Hi this is new method");
        myPractice mp = new myPractice();
        mp.myLIst();

        mp.myMapCollection();

        System.out.println("--------------------------------------------");
        mp.myFileSystem();
        System.out.println("--------------------------------------------");

        mp.myIOStream_FileSystem();


        System.out.println("--------------JSON ------------------------------");
        setup();

//        UpdateExistingJsonTest();

    }


    void myLIst() {

        List<String> sweets = new ArrayList<String>();
        sweets.add("chips");
        sweets.add("banana");
        sweets.add("mixture");

        Iterator<String> lst = sweets.iterator();
        while (lst.hasNext()) {
            System.out.println("iterator : " + lst.next());
        }


        for (String s : sweets) {
            System.out.println(" for loop : " + s);
        }

        for (int i = 0; i < sweets.size(); i++) {
            System.out.println("for index loop : " + sweets.get(i));
        }


        sweets.forEach((String s) -> {
            System.out.println(" foreach loop : " + s);
        });
    }


    void myMapCollection() {

        Map<String, String> hm = new HashMap<String, String>();
        hm.put("one", "1");
        hm.put("elven", "11");
        hm.put("twentytwo", "22");
        hm.put("thirtythree", "33");

        Iterator<String> itr = hm.keySet().iterator();
        while (itr.hasNext()) {
            System.out.println(itr.next() + " KEY  map iterator - value  " + hm.get(itr.next()));
        }


        for (String k : hm.keySet()) {
            System.out.println(k + "  key map for loop  - value :  " + hm.get(k));
        }

        hm.keySet().forEach((String k) -> {
            System.out.println(k + "  key map forEach   - value :  " + hm.get(k));
        });


    }


    void myFileSystem() throws IOException {

        Path path = Paths.get("C:\\JP_Work\\Selenium\\BasicPrj\\src\\main\\resources\\testdata\\mystory.txt");

        //  File file = new File(path.toUri());

        System.out.println(path.getParent());

        String data = Files.readString(path);
        data = data.replace("2021 active marketing. All Rights Reserved.", "End of file");
        System.out.println(data);

        Files.writeString(path, data, StandardOpenOption.CREATE);


    }


    void myIOStream_FileSystem() throws IOException {


        FileInputStream fis = new FileInputStream("C:\\JP_Work\\Selenium\\BasicPrj\\src\\main\\resources\\testdata\\mystory.txt");
        //  File file = new File(path.toUri());

//        System.out.println(path.getParent());

        int data = fis.read();

        System.out.println(data);
        fis.close();


    }

    public static void setup() throws IOException {
        String file = "C:\\JP_Work\\Selenium\\BasicPrj\\src\\main\\resources\\testdata\\myjson.json";
        String json = new String(Files.readAllBytes(Paths.get(file)));
        System.out.println(json);


        List<Object> names = JsonPath.read(json, "$.widget.window.locations[*].name");
        System.out.println("names" + names);

//        List<Object> names1 = JsonPath.read(json, "$.widget.window.title");


        String widgetTitle = JsonPath.read(json, "$.widget.window.title");
        System.out.println("Client Info" + widgetTitle);



//        System.out.println("title " + finaljson.jsonString());


        for (int i = 0; i < 2; i++) {
            json =   JsonPath.parse(json).put("$.widget.window.locations[" + i + "]", "name", "newtitle"+i).jsonString();
          //  json.set("widget.window.locations[" + i + "].name", "myfirstname" + i).jsonString();
        }

        System.out.println("myJSON  " + json);

//        System.out.println(new DataFormatter().formatCellValue(resultRow.getCell(0)));
        //https://stackoverflow.com/questions/22221700/retrieve-integer-values-from-excel-using-java


    }




        public static void UpdateExistingJsonTest()throws Exception {
            String jsonString = "{\"id\":\"115\", \"name\":\"Raja\", \"address\":[{\"area\":\"Madhapur\", \"city\":\"Hyderabad\"}]}";
            StringReader reader = new StringReader(jsonString);
            JsonReader jsonReader = Json.createReader(reader);
            System.out.println("Existing JSON: \n" + jsonString);
            StringWriter writer = new StringWriter();
            JsonWriter jsonWriter = Json.createWriter(writer);
            JsonObject jsonObject = jsonReader.readObject();
            JsonBuilderFactory jsonBuilderFactory = Json.createBuilderFactory(null);
            JsonObjectBuilder jsonObjectBuilder = jsonBuilderFactory.createObjectBuilder();
            for(String key : jsonObject.keySet()) {
                jsonObjectBuilder.add(key, jsonObject.get(key));
            }
            jsonObjectBuilder.add("Contact Number", "9959984000");
            jsonObjectBuilder.add("Country", "India");
            jsonObject = jsonObjectBuilder.build();
            jsonWriter.writeObject(jsonObject);
            System.out.println("new JSON: \n" + jsonObject);
        }


}


