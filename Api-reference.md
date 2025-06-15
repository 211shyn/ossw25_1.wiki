## 📡 API 레퍼런스

---

### 1. 🧠 GPT 요약 API (OpenAI)  
사용자가 작성한 일기를 요약하는 데 사용됩니다.

- **종류**: 외부 API  
- **엔드포인트**: https://api.openai.com/v1/chat/completions  
- **메서드**: POST  
- **요청 헤더**:

```json
{
  "Authorization": "Bearer YOUR_API_KEY",
  "Content-Type": "application/json"
}
```

- **요청 바디 예시**:

```json
{
  "model": "gpt-3.5-turbo",
  "messages": [
    { "role": "system", "content": "당신은 일기를 요약하는 도우미입니다." },
    { "role": "user", "content": "오늘 나는 학교에서 친구들과 점심을 먹었다. ..." }
  ]
}
```

- **응답 예시**:

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "사용자는 학교에서 친구들과 점심을 먹으며 즐거운 시간을 보냈습니다."
      }
    }
  ]
}
```

---

### 2. 🔐 Firebase 인증 API  
사용자의 로그인 및 인증 처리에 사용됩니다.

- **종류**: 외부 API (Firebase Auth SDK 사용)  
- **기능**: 이메일/비밀번호 로그인, 구글 계정 로그인 (선택)

- **초기화 코드 예시 (`main.dart`)**:

```dart
await Firebase.initializeApp(
  options: DefaultFirebaseOptions.currentPlatform,
);
```

- **사용 예시 (`login.dart`)**:

```dart
FirebaseAuth.instance.signInWithEmailAndPassword(
  email: userEmail,
  password: userPassword,
);
```

---

### 3. 📁 Firebase Storage API (파일 업로드 및 다운로드)  
앱에서 음성 파일 또는 일기 데이터를 Firebase Storage에 업로드하거나, 저장된 데이터를 다운로드하는 데 사용됩니다.

---

#### 🔼 파일 업로드

- **기능**: 로컬에서 녹음된 음성 파일 또는 텍스트 파일을 Firebase Storage에 업로드

- **사용 예시**:

```dart
import 'package:firebase_storage/firebase_storage.dart';
import 'dart:io';

Future<void> uploadFile(File file, String filePathInStorage) async {
  final storageRef = FirebaseStorage.instance.ref();
  final fileRef = storageRef.child(filePathInStorage);

  try {
    await fileRef.putFile(file);
    print('✅ 업로드 성공');
  } on FirebaseException catch (e) {
    print('❌ 업로드 실패: ${e.code}');
  }
}
```

---

#### 🔽 파일 다운로드

- **기능**: Firebase Storage에서 저장된 파일의 URL을 받아 로컬로 다운로드하거나, 바로 재생

- **사용 예시**:

```dart
Future<String> getDownloadURL(String filePathInStorage) async {
  final ref = FirebaseStorage.instance.ref().child(filePathInStorage);
  return await ref.getDownloadURL();
}
```

---

#### 🛠️ Firebase Storage 권한 설정 (Firebase 콘솔 > Storage > 규칙):

```js
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if true; // 개발 중 임시 설정
    }
  }
}
```

> ⚠️ 실제 서비스에서는 인증된 사용자만 접근 가능하도록 설정해야 합니다.

---

### 4. ⚙️ FastAPI 내부 서버  
Flutter 앱 ↔ GPT 요약 API 사이에서 **중계 역할**을 하는 Python 백엔드입니다.  
OpenAI 키 보호, 요청 형식 정리, 에러 핸들링을 담당합니다.

- **종류**: 내부 REST API 서버 (Python + FastAPI)
- **호출 예시 (Flutter → FastAPI)**:

```http
POST /summarize
Content-Type: application/json

{
  "text": "오늘 나는 GPT 문서를 작성했다. 매우 유익한 하루였다."
}
```

- **FastAPI 라우트 예시 (`main.py`)**:

```python
from fastapi import FastAPI, Request
from pydantic import BaseModel

app = FastAPI()

class Diary(BaseModel):
    text: str

@app.post("/summarize")
def summarize(diary: Diary):
    # GPT 요청 로직
    return {"summary": "사용자는 GPT 문서를 작성하며 유익한 하루를 보냈습니다."}
```

---

### 5. 🎙️ Google Speech-to-Text API  
사용자의 음성 입력을 텍스트로 변환합니다.

- **종류**: 외부 API (Google Cloud Speech-to-Text)  
- **사용 방식**: 녹음된 음성 파일을 전송 → 텍스트 응답 수신

- **요청 흐름**:  
  Flutter → FastAPI 서버 → Google STT API 요청 → 텍스트 응답 반환

- **FastAPI 서버 측 요청 예시**:

```python
from google.cloud import speech
import io

def transcribe_audio(path):
    client = speech.SpeechClient()

    with io.open(path, "rb") as audio_file:
        content = audio_file.read()

    audio = speech.RecognitionAudio(content=content)
    config = speech.RecognitionConfig(
        encoding=speech.RecognitionConfig.AudioEncoding.LINEAR16,
        language_code="ko-KR"
    )

    response = client.recognize(config=config, audio=audio)
    return response.results[0].alternatives[0].transcript
```

- **응답 예시**:

```json
{
  "transcript": "오늘 나는 음성 인식을 테스트해 보았다."
}
```

---

> ✅ 참고: Google Cloud 인증 키 및 STT 활성화 필요. FastAPI 서버에 `.json` 키 파일을 안전하게 보관.