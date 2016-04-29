1.需要AFNetworking >=3.0版本

2.把文件夹 CLNetworking 拖入工程

3.引头文件 #import "CLNetworking.h"

4.Appdelegate 实现 检查网络状态
[CLNetworkingManager checkNetworkLinkStatus];  

5.网络请求

    // GET请求
    [CLNetworkingManager getNetworkRequestWithUrlString:stringUrl parameters:nil isCache:YES succeed:^(id data) {
        NSLog(@"%@",data);
    } fail:^(NSString *error) {
        NSLog(@"%@", error);
    }];