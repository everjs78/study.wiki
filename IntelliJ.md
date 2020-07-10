# python sdk configure
* platform_settings/sdk에 venv 등으로 만들어진 작업환경안의 python or python3를 지정하여 sdk생성
* project/project_sdk에 위에서 만든 python sdk를 지정
* project_settings/modules/ 에 Dependencies/Module SDK를 정확하게 지정
* python src디렉토리를 src root로 지정한다.

# flask Configuration
    Edit Configuration

    아래 방식은 flask run이 아닌 main.py를 직접 실행하는 방식이다.

    * script path
    > project/src/main.py
    
    * Environment var
    PYTHONUNBUFFERED=1;PYDEVD_USE_FRAME_EVAL=NO;FLASK_ENV=development;LC_ALL=en_US.UTF-8;FLASK_APP=main.py;FLASK_DEBUG=1
    
    * Working directory
     project/src
    
    * python interpreter
    venv interpreter를 지정
# regexp
* group 패턴 replace
    * grouping - (pattern)
         * 전체를 grouping 하려면 (전체pattern)
    * replace - $1 ~ $n

