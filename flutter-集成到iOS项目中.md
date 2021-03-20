## 1. 创建fultter模版  
  cd ~/xxxx/xxxx  // flutter项目文件夹  最好不要创建到iOS项目内部 一般多个端同一份 最好独立出来
  flutter create -t module flutter_module(flutter 项目名次)   
## 2. 创建依赖
  flutter_application_path = '../flutter_module/'#(flutter项目路径)  
  load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')  ## # ## 
  target 'iOSDemo' do  
    use_frameworks!  
    install_all_flutter_pods(flutter_application_path)  
  end  
## 3. 运行flutter模版  
   cd ~/xxxx/xxxx // (flutter项目路径)  
   flutter run // 把.ios和.android等flutter配置生成出来  
## 4. 执行podinstall  
   cd ~/xxxx/xxxx // (iOS项目路径)  
   pod install  
## 5. 禁用bitcode，设置环境变量  
   找到你的target，Build Settings->Build Options->Enable Bitcode设置为NO，另外在Preprocessor Macros添加FLUTTER_BUILD_MODE=Debug和FLUTTER_BUILD_MODE=Release，如果还有其他环境需要根据情况选择Debug或Release。