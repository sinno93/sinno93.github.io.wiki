//
//  myUrlProtocol.m
//  errorBack
//
//  
//

#import "myUrlProtocol.h"

@implementation myUrlProtocol
+ (BOOL)canInitWithRequest:(NSURLRequest*)theRequest{
    NSLog(@"canInit-URL:%@",[theRequest URL]);
    if ([NSURLProtocol propertyForKey:@"MyURLProtocolHandledKey" inRequest:theRequest]) {
        return NO;
    }
    return YES;
}
+ (NSURLRequest *)canonicalRequestForRequest:(NSURLRequest *)request
{   NSLog(@"canoni");
//    request.URL = NSURL
    NSString* url =[[NSString alloc]initWithFormat:@"%@",[request URL]];
    // 判断缓存中是否存在该文件，若存在则从缓存中读取
//    if([url isEqualToString:@"http://www.baidu.com/"]){
//      NSURL*newUrl = [NSURL URLWithString:@"http://www.sina.com"];
//      NSURLRequest *newRequest =[NSURLRequest requestWithURL:newUrl];
//        return newRequest;
//    }
    return request;
}
+ (BOOL)isFileInCacheWith:(NSString*)url{
    
    NSFileManager *fileManager = [NSFileManager defaultManager];

  //  NSString *filePath = [self getFilePath:[self stringFormat:url] ];
    return YES;
}
+ (BOOL)requestIsCacheEquivalent:(NSURLRequest *)a
                       toRequest:(NSURLRequest *)b
{
    NSLog(@"requestIsCache");
    return [super requestIsCacheEquivalent:a toRequest:b];
}
- (void)startLoading {
    NSLog(@"startLoading");
    NSMutableURLRequest *newRequest = [self.request mutableCopy];
    [newRequest setTimeoutInterval:20];
    [NSURLProtocol setProperty:@YES forKey:@"MyURLProtocolHandledKey"inRequest:newRequest];
//    self.connection = [NSURLConnection connectionWithRequest:mutableReqeust delegate:self];
    self.connection = [NSURLConnection connectionWithRequest:newRequest delegate:self];
}
//- (void)startLoading
//{
//    NSMutableURLRequest *mutableReqeust = [[self request] mutableCopy];
//    [myUrlProtocol applyCustomHeaders:mutableReqeust];
//    [NSURLProtocol setProperty:@(YES)
//                        forKey:YXURLProtocolHandled
//                     inRequest:mutableReqeust];
//    
//    self.connection = [NSURLConnection connectionWithRequest:mutableReqeust
//                                                    delegate:self];
//}
- (void)stopLoading
{
    NSLog(@"stopLoading");
    [self.connection cancel];
    self.connection = nil;
}
- (void)connection:(NSURLConnection *)connection didReceiveResponse:(NSURLResponse *)response
{
    self.responseData = [[NSMutableData alloc] init];
    [self.client URLProtocol:self didReceiveResponse:response cacheStoragePolicy:NSURLCacheStorageNotAllowed];
}

- (void)connection:(NSURLConnection *)connection didReceiveData:(NSData *)data {
    [self.responseData appendData:data];
    [self.client URLProtocol:self didLoadData:data];
}

- (void)connectionDidFinishLoading:(NSURLConnection *)connection {
    //NSLog(@"%@",self.responseData);
    NSString* url =[[NSString alloc]initWithFormat:@"%@",[connection.currentRequest URL]];
    NSLog(@"%@", [myUrlProtocol stringFormat:url] );
    [self.responseData writeToFile:[myUrlProtocol getFilePath:[myUrlProtocol stringFormat:url] ] atomically:YES];
    [self.client URLProtocolDidFinishLoading:self];
}
- (void)connection:(NSURLConnection *)connection didFailWithError:(NSError *)error
{
    [self.client URLProtocol:self didFailWithError:error];
  
    NSLog(@"error:%@", [error localizedDescription]);
}
+ (NSString*)stringFormat:(NSString*)oriStr{
    NSMutableString *curStr =[[NSMutableString alloc] initWithString:[oriStr stringByReplacingOccurrencesOfString:@"." withString:@"_"]];
    curStr = [[NSMutableString alloc] initWithString:[curStr stringByReplacingOccurrencesOfString:@"/" withString:@"_"]];
    curStr = [[NSMutableString alloc] initWithString:[curStr stringByReplacingOccurrencesOfString:@":" withString:@"_"]];
    return curStr;
}
// 返回错误日志所在的目录
+(NSString *)getFilePath:(NSString*)url{
    return [[self getErrorLogDirectory]stringByAppendingPathComponent:url];
}
+(NSString*)getErrorLogDirectory{
    return [[self documentsDirectory]stringByAppendingPathComponent:@"MyCache"];
}
// Documents目录所在的位置
+(NSString*)documentsDirectory{
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *documentsDirectory = [paths firstObject];
    return documentsDirectory;
}


@end

