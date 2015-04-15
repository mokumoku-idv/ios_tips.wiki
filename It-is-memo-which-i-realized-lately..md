# to produce build error
* you must check target of build error.does it located at Test Target?If this file does not need test on Test Target,you should get rid of it from Test Target.

# extension
for example you want to add function at uiviewcontroller.
But you can't edit uiviewcontroller.And it is troublesome to create function on extended uiviewcontroller.
this code is example of extension.
```
extension NSDictionary{
    func urlEncodedString() -> String {
        
        var parts:NSMutableArray = NSMutableArray()
        for key in self.allKeys {
            
            let sKey = key as String
            let value:String = self.objectForKey(key) as String
            let eValue = value.stringByAddingPercentEscapesUsingEncoding(NSUTF8StringEncoding)!
            var part:String! = (sKey+"="+eValue) as String!
            parts.addObject(part)
        }
        return parts.componentsJoinedByString("&")
    }
}
```
above code is extension of nsdictionary.
you can use it as function of nsdictionary. 

# to get rid of space at uitableview header which is uitableview with grouped
```
func tableView(tableView: UITableView, heightForHeaderInSection section: Int) -> CGFloat{
    return CGFloat.min
}
    
```

# to fix space uitableview sepalator
I create extension because i might use it so many times.
```
import UIKit


extension  UIViewController{
    func setResizeSepalator(){
        let version = NSString(string: UIDevice.currentDevice().systemVersion).doubleValue
        UITableView.appearance().separatorInset = UIEdgeInsetsZero
        UITableViewCell.appearance().separatorInset = UIEdgeInsetsZero
        if version >= 8 {
            UITableView.appearance().layoutMargins = UIEdgeInsetsZero
            UITableViewCell.appearance().layoutMargins = UIEdgeInsetsZero
        }
  
```
# to pay attention to autolayout
* you should create @1x size parts.
* you should not think what main storyboard size is correct.

# what is delegate
* like interface of java.
* for example, you can use it when you should notify another class after connecting to internet.
```
//
//  ConnectionBySession.swift
//  ShotAlertForSwift
//
//  Created by 平塚 俊輔 on 2015/04/07.
//  Copyright (c) 2015年 &#24179;&#22618;&#12288;&#20426;&#36628;. All rights reserved.
//

protocol ConnectionResultBySession{
    func showResult(resultMessage: String?) -> Void
    func handleErrorForConnection()
}

public class ConnectionBySession : NSObject,NSURLSessionDataDelegate{
    
    // 参考:
    // NSURLConnection ttp://stackoverflow.com/questions/24176362/ios-swift-and-nsurlconnection
    // Delegate, Protocol ttp://qiita.com/mochizukikotaro/items/a5bc60d92aa2d6fe52ca
    
    // nilが入ってるなんてあり得ない！
    var urlStr : String
    var data : NSMutableData? = nil
    var delegate : ConnectionResultBySession!
    var error:NSError?
    var status:Int?
    var session:NSURLSession!
    
    // コンストラクタ
    public init(urlStr: String) {
        self.data = NSMutableData()
        self.urlStr = urlStr
    }
    
    // アクセス
    public func doConnect() -> Void{
        println(urlStr)
        var url : NSURL = NSURL(string: urlStr)!
        
        //タイムアウトは15秒
        var config = NSURLSessionConfiguration.defaultSessionConfiguration()
        config.timeoutIntervalForRequest = 15
        //
        self.session = NSURLSession(configuration: config,
            delegate: self,
            delegateQueue: NSOperationQueue.mainQueue())
        
        var task:NSURLSessionDataTask = self.session.dataTaskWithURL(url)
        task.resume()
    }
    
    public func URLSession(session: NSURLSession, dataTask: NSURLSessionDataTask, didReceiveResponse response: NSURLResponse, completionHandler: (NSURLSessionResponseDisposition) -> Void){
        println("request_start")
        
        if response.isKindOfClass(NSHTTPURLResponse){
            let httpURLResponse:NSHTTPURLResponse = response as NSHTTPURLResponse
            
            self.status = httpURLResponse.statusCode
            
            
            if self.status == 200{
                //println("success")
                
                let disposition:NSURLSessionResponseDisposition = NSURLSessionResponseDisposition.Allow
                completionHandler(disposition)
            }else{
                self.delegate.handleErrorForConnection()
            }
        }
        
        
    }
    public func URLSession(session: NSURLSession, dataTask: NSURLSessionDataTask, didBecomeDownloadTask downloadTask: NSURLSessionDownloadTask){
        println("didBecomeDownloadTask")
    }
    
    public func URLSession(session: NSURLSession, dataTask: NSURLSessionDataTask, didReceiveData data: NSData){
        
        //        let json : String = NSString(data: data, encoding: NSUTF8StringEncoding)!
        //        println(json)
        
        
        self.data!.appendData(data)
        self.delegate.showResult("success")
        
        
        
    }
    
    public func URLSession(session: NSURLSession, task: NSURLSessionTask, didCompleteWithError error: NSError?){
        println(error)
        if error != nil{
            //println("didCompleteWithError")
            self.delegate.handleErrorForConnection()
        }
        
        
    }
    public func URLSession(session: NSURLSession, didBecomeInvalidWithError error: NSError?){
        println(error)
        
        if error != nil{
            //println("didCompleteWithError")
            self.delegate.handleErrorForConnection()
        }
    }
    
    func cancelConnect(){
        self.session.getTasksWithCompletionHandler
            {
                (dataTasks, uploadTasks, downloadTasks) -> Void in
                
                self.cancelTasksByUrl(dataTasks     as [NSURLSessionTask])
                
        }
    }
    
    private func cancelTasksByUrl(tasks: [NSURLSessionTask])
    {
        for task in tasks
        {
            task.cancel()
        }
    }
}

```
I want to share it on github.

# how to check memory

# not to be able to parse data from connection
* I don't know why raw data did not get to be parsed.
```
Optional(Error Domain=NSCocoaErrorDomain Code=3840 "The operation couldn’t be completed. (Cocoa error 3840.)" (Unterminated string around character 19793.) UserInfo=0x170477200 {NSDebugDescription=Unterminated string around character 19793.})
```
* However I got to parse data by following code.
```
public func URLSession(session: NSURLSession, dataTask: NSURLSessionDataTask, didReceiveData data: NSData){
        
        //        let json : String = NSString(data: data, encoding: NSUTF8StringEncoding)!
        //        println(json)
        
        
        self.data!.appendData(data)
        self.delegate.showResult("success")
        
        
        
    }
```
raw data was added to another nsmutabledata.

* However,I don't get rid of above error.I must resolve this problem.
 
