1. 创建fultter模版  
  cd ~/xxxx/xxxx  // flutter项目文件夹  最好不要创建到平台项目内部 一般多个端同一份 最好独立出来
  flutter create -t module flutter_module(flutter 项目名次)  
2. 创建依赖
  flutter_application_path = '../flutter_module/'#(flutter项目路径)  
  load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')  

  target 'iOSDemo' do  
    use_frameworks!
    install_all_flutter_pods(flutter_application_path)
  end '