# 부록

📖 [◀ 이전: 18장. 실전 프로젝트와 성능 최적화](ch18-실전프로젝트와성능최적화.md) | [목차](00-목차.md)

---

이 부록은 C++ OpenCV 프로젝트를 실제로 빌드하고 디버깅할 때 자주 찾아보는 핵심 레퍼런스를 한곳에 모았습니다. CMake 설정 치트시트, 핵심 OpenCV C++ API 요약, Python(`cv2`)과 C++ OpenCV의 차이점 및 전환 팁, 그리고 심화 학습을 위한 공식 참고 자료를 수록했습니다.

---

## A. CMake 치트시트

현대 C++ OpenCV 프로젝트에서는 `CMake`가 사실상의 표준 빌드 시스템입니다. 아래 템플릿은 C++20과 OpenCV 4.x를 사용하는 최소 구성입니다.

### A.1 기본 `CMakeLists.txt` 템플릿

```cmake
cmake_minimum_required(VERSION 3.16)
project(OpenCVApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# OpenCV 패키지 탐색 (필요 시 OpenCV_DIR 지정)
find_package(OpenCV REQUIRED)
message(STATUS "OpenCV version: ${OpenCV_VERSION}")
message(STATUS "OpenCV libraries: ${OpenCV_LIBS}")

add_executable(app src/main.cpp)
target_include_directories(app PRIVATE ${OpenCV_INCLUDE_DIRS})
target_link_libraries(app PRIVATE ${OpenCV_LIBS})

# 경고 옵션 및 최적화
if(MSVC)
    target_compile_options(app PRIVATE /W4 /utf-8)
else()
    target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic)
endif()
```

### A.2 특정 모듈만 선택해서 링크하기

빌드 크기나 의존성을 줄이고 싶을 때는 필요한 모듈만 명시할 수 있습니다.

```cmake
find_package(OpenCV REQUIRED COMPONENTS core imgproc imgcodecs highgui videoio dnn)
```

### A.3 자주 쓰는 CMake 빌드 명령

| 작업 | 명령어 (Linux / macOS / Windows PowerShell 공통) |
|---|---|
| Configure (Release) | `cmake -B build -DCMAKE_BUILD_TYPE=Release` |
| Configure (OpenCV 경로 직접 지정) | `cmake -B build -DOpenCV_DIR=/path/to/opencv/build` |
| vcpkg 툴체인 연동 | `cmake -B build -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg.cmake` |
| Build (병렬) | `cmake --build build --config Release --parallel` |
| Clean 재빌드 | `cmake --build build --config Release --clean-first` |

### A.4 빌드 시 자주 만나는 오류 해결

- **`Could not find a package configuration file provided by "OpenCV"`**: `OpenCVConfig.cmake`가 있는 디렉터리를 `-DOpenCV_DIR=...` 또는 환경 변수 `OpenCV_DIR`로 지정하세요.
- **실행 시 `opencv_world4xx.dll`을 찾을 수 없음 (Windows)**: OpenCV의 `bin` 디렉터리를 `PATH`에 추가하거나 실행 파일과 같은 폴더로 DLL을 복사하세요.
- **Debug/Release 런타임 불일치 (Windows MSVC)**: Debug 빌드는 `opencv_world4xxd.lib`, Release 빌드는 `opencv_world4xx.lib`를 링크해야 합니다. CMake의 `find_package(OpenCV REQUIRED)`를 사용하면 자동으로 구분됩니다.
- **한글 주석/문자열 인코딩 경고 (MSVC)**: `target_compile_options(app PRIVATE /utf-8)` 옵션을 추가하세요.

---

## B. OpenCV C++ 핵심 API 레퍼런스

### B.1 행렬 생성 및 메모리 관리 (`core`)

| 함수 / 메서드 | 설명 |
|---|---|
| `cv::Mat::zeros(rows, cols, type)` | 모든 원소가 0인 행렬 생성 (예: `CV_8UC3`, `CV_32FC1`) |
| `cv::Mat::ones(rows, cols, type)` | 모든 원소가 1인 행렬 생성 |
| `mat.clone()` / `mat.copyTo(dst)` | 픽셀 데이터까지 깊은 복사(Deep Copy) 수행 |
| `mat(cv::Rect(x, y, w, h))` | 제로카피(Zero-copy) 관심 영역(ROI) 뷰 생성 |
| `mat.convertTo(dst, rtype, alpha, beta)` | 비트 깊이 변환 및 선형 스케일링 (`alpha * x + beta`) |
| `mat.reshape(cn, rows)` | 데이터 복사 없이 채널 수 또는 행 수 변경 |
| `cv::split(src, channels)` / `cv::merge(channels, dst)` | 다채널 행렬 분리 및 결합 |

### B.2 입출력 및 GUI (`imgcodecs`, `videoio`, `highgui`)

| 함수 / 클래스 | 설명 |
|---|---|
| `cv::imread(path, flags)` | 이미지 로드 (`IMREAD_COLOR`, `IMREAD_GRAYSCALE`, `IMREAD_UNCHANGED`) |
| `cv::imwrite(path, img, params)` | 이미지 저장 (JPEG 품질, PNG 압축 레벨 지정 가능) |
| `cv::VideoCapture` | 웹캠, 동영상 파일, RTSP 스트림 입력 |
| `cv::VideoWriter` | 동영상 파일 저장 (`fourcc`, `fps`, `cv::Size(w, h)`, `isColor`) |
| `cv::imshow(winname, mat)` | 윈도우에 이미지 표시 (`CV_8U`, `CV_16U`, `CV_32F` 등 지원) |
| `cv::waitKey(delay)` | 키 입력 대기(ms 단위, `0`은 무한 대기) |

### B.3 영상 처리 및 변환 (`imgproc`)

| 함수 | 설명 |
|---|---|
| `cv::cvtColor(src, dst, code)` | 색공간 변환 (`COLOR_BGR2GRAY`, `COLOR_BGR2HSV`, `COLOR_BGR2RGB`) |
| `cv::resize(src, dst, dsize, fx, fy, interp)` | 크기 변환 (`INTER_AREA` 축소, `INTER_LINEAR`/`INTER_CUBIC` 확대) |
| `cv::GaussianBlur(src, dst, ksize, sigmaX)` | 가우시안 블러 (노이즈 제거) |
| `cv::Canny(img, edges, t1, t2)` | Canny 에지 검출 |
| `cv::threshold(...)` / `cv::adaptiveThreshold(...)` | 전역 / 적응형 이진화 |
| `cv::morphologyEx(src, dst, op, kernel)` | 열림(`OPEN`), 닫힘(`CLOSE`), 그라디언트 등 모폴로지 연산 |
| `cv::findContours(img, contours, mode, method)` | 이진 영상에서 외곽선 추출 |
| `cv::approxPolyDP(curve, approx, eps, closed)` | 윤곽선 다각형 근사 |
| `cv::getPerspectiveTransform` / `cv::warpPerspective` | 4점 원근 변환 행렬 계산 및 영상 와핑 |
| `cv::HoughLinesP(...)` / `cv::HoughCircles(...)` | 확률적 허프 직선 / 원 검출 |

### B.4 특징점, 비디오 분석, DNN (`features2d`, `video`, `dnn`)

| 함수 / 클래스 | 설명 |
|---|---|
| `cv::ORB::create(...)` / `cv::SIFT::create(...)` | 특징점 검출기 및 디스크립터 생성 |
| `cv::BFMatcher` / `cv::FlannBasedMatcher` | 특징점 디스크립터 매칭 |
| `cv::findHomography(srcPts, dstPts, cv::RANSAC)` | RANSAC 기반 호모그래피 행렬 추정 |
| `cv::createBackgroundSubtractorMOG2(...)` | MOG2 적응형 배경 제거기 생성 |
| `cv::calcOpticalFlowPyrLK(...)` | Lucas-Kanade 희소 광학 흐름 추적 |
| `cv::calcOpticalFlowFarneback(...)` | Farnebäck 밀집 광학 흐름 계산 |
| `cv::CascadeClassifier` | Haar/LBP 캐스케이드 객체 검출 |
| `cv::dnn::readNet(...)` | ONNX, Caffe, TensorFlow, Darknet 모델 로드 |
| `cv::dnn::blobFromImage(...)` | DNN 입력용 4D 텐서(`NCHW`) 생성 |
| `cv::dnn::NMSBoxes(...)` | 중복 바운딩 박스 비최대 억제(NMS) |

---

## C. Python(`cv2`) vs C++ OpenCV 비교

Python(`cv2`)으로 프로토타입을 만든 뒤 성능·배포를 위해 C++로 포팅하거나, 두 언어를 함께 다룰 때 자주 헷갈리는 차이점을 정리했습니다.

### C.1 문법 및 개념 대응표

| 항목 | Python (`cv2`) | C++ (`cv`) |
|---|---|---|
| 영상 타입 | `numpy.ndarray` | `cv::Mat` (또는 `cv::UMat`) |
| 크기(shape) | `img.shape` → `(rows, cols, channels)` | `img.rows`, `img.cols`, `img.channels()` |
| `cv::Size` 순서 | `(width, height)` | `cv::Size(width, height)` = `(cols, rows)` |
| 기본 컬러 채널 | BGR | BGR |
| 복사(깊은 복사) | `img.copy()` | `img.clone()` |
| 단순 대입 | 참조 공유 (`b = a`) | 헤더/데이터 참조 공유 (`cv::Mat b = a;`) |
| ROI 슬라이싱 | `img[y1:y2, x1:x2]` | `img(cv::Rect(x1, y1, x2 - x1, y2 - y1))` |
| 픽셀 접근 | `img[y, x]` (또는 벡터화 슬라이싱) | `img.ptr<cv::Vec3b>(y)[x]` / `img.at<cv::Vec3b>(y, x)` |
| 빈 이미지 확인 | `if img is None:` | `if (img.empty())` |
| 반환값 구조 | 튜플 반환 (`ret, mask = cv2.threshold(...)`) | 출력 인자 참조 전달 또는 반환값 |
| 상수 네임스페이스 | `cv2.COLOR_BGR2GRAY` | `cv::COLOR_BGR2GRAY` |

### C.2 자주 발생하는 포팅 실수 4가지

1. **`row/col`과 `x/y` 혼동**: `img.at<T>(row, col)`은 **`(y, x)`** 순서이고, `cv::Point(x, y)`와 `cv::Size(w, h)`는 **`(x, y)`** 순서입니다.
2. **얕은 복사(shallow copy)로 인한 원본 훼손**: C++에서도 `cv::Mat dst = src;`는 데이터를 복사하지 않습니다. 독립된 복사본이 필요하면 반드시 `src.clone()`을 사용하세요.
3. **타입 불일치**: Python에서는 NumPy가 암묵적 형변환을 해주는 경우가 많지만, C++에서는 `CV_8U`와 `CV_32F`를 섞어 `cv::add()`나 `cv::multiply()`를 호출하면 런타임 예외가 발생합니다. `convertTo()`로 비트 깊이를 맞추세요.
4. **`uint8` 오버플로/언더플로**: `cv::Mat` 원소에 일반 C++ 산술(`row[x] + 50`)을 적용하면 255를 넘을 때 0으로 래핑(wrap-around)됩니다. 반드시 `cv::saturate_cast<uchar>(row[x] + 50)`을 사용하세요.

---

## D. 자주 쓰는 컴파일/실행 점검 명령 (치트시트)

```bash
# 시스템에 설치된 OpenCV 버전 확인 (pkg-config 지원 환경)
pkg-config --modversion opencv4

# 단일 cpp 파일 빠른 컴파일 테스트 (Linux / macOS)
g++ -std=c++20 -O2 main.cpp -o main $(pkg-config --cflags --libs opencv4)

# OpenCV 빌드 정보(CUDA, OpenCL, TBB, FFmpeg 지원 여부) 확인
# 코드 내에서: std::cout << cv::getBuildInformation() << '\n';
```

`cv::getBuildInformation()`은 런타임에 현재 링크된 OpenCV가 어떤 가속 백엔드(OpenCL, CUDA, AVX2, TBB, IPP)와 비디오 백엔드(FFmpeg, GStreamer, MSMF)를 지원하는지 확인하는 가장 확실한 방법입니다.

---

## E. 참고 자료

### 공식 문서 및 저장소

- **OpenCV 공식 문서 (4.x)**: https://docs.opencv.org/4.x/
- **OpenCV 공식 GitHub 저장소**: https://github.com/opencv/opencv
- **OpenCV Contrib 확장 모듈 저장소**: https://github.com/opencv/opencv_contrib
- **OpenCV Model Zoo (DNN 사전 학습 모델)**: https://github.com/opencv/opencv_zoo

### 추천 도서 및 학습 리소스

- **Learning OpenCV 3/4** (Adrian Kaehler, Gary Bradski) — OpenCV 창시자와 핵심 기여자가 쓴 깊이 있는 원리서
- **Computer Vision: Algorithms and Applications (2nd ed.)** (Richard Szeliski) — 컴퓨터 비전 수학 및 알고리즘의 표준 교과서 (온라인 무료 열람 가능)
- **LearnOpenCV 블로그**: https://learnopencv.com/ — 실전 C++/Python 튜토리얼과 최신 딥러닝 모델 연동 예제

---

## 요약

- `CMake`에서는 `find_package(OpenCV REQUIRED)`와 C++20 표준, Release 빌드 설정을 기본 템플릿으로 삼는 것이 가장 안정적입니다.
- `core`, `imgcodecs`, `videoio`, `imgproc`, `features2d`, `video`, `dnn` 모듈의 대표 API만 숙지해도 대부분의 실무 비전 파이프라인을 구현할 수 있습니다.
- Python(`cv2`)에서 C++로 옮길 때는 `(y, x)` vs `(x, y)` 순서, 얕은 복사, 타입 일치, `cv::saturate_cast` 네 가지를 가장 먼저 점검하세요.
- 환경 문제가 의심될 때는 `cv::getBuildInformation()`으로 링크된 OpenCV의 가속/코덱 지원 상태를 직접 확인하는 것이 가장 빠릅니다.

---

## 연습문제

1. 부록 A의 `CMakeLists.txt` 템플릿을 복사해 본인의 개발 환경에 `core`, `imgproc`, `highgui`만 링크하는 최소 프로젝트를 구성하고 Release 모드로 빌드해 보세요.
2. `cv::getBuildInformation()`의 출력을 파일로 저장한 뒤, 현재 환경에서 `OpenCL`, `CUDA`, `TBB`, `FFmpeg`, `ONNX` 관련 지원 여부를 표로 정리해 보세요.
3. 18장의 문서 스캐너에서 사용한 `cv::Mat` 주요 함수들을 부록 B의 모듈 분류(`core`, `imgcodecs`, `imgproc`, `highgui`)별로 매핑해 보세요.
4. Python(`cv2`)으로 작성된 짧은 이미지 전처리 스니펫(리사이즈 → 그레이스케일 → ROI 크롭 → 저장)을 부록 C의 대응표를 참고해 C++20 코드로 직접 포팅해 보세요.
5. `cv::Mat`의 얕은 복사와 깊은 복사, 그리고 `cv::saturate_cast<uchar>`를 사용하지 않았을 때 발생하는 오버플로를 재현하는 30줄 이내의 최소 테스트 프로그램을 작성해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트와 성능 최적화](ch18-실전프로젝트와성능최적화.md) | [목차](00-목차.md)
