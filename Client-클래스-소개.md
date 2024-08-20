# Client
### ⚙ 서버와 연결 및 데이터 송수신
### 📄 코드

<details>
    <summary> 데이터 수신 코드 </summary>
    <div markdown="1">

```c++
unsigned int ThreadRecv(LPVOID p, SOCKET& sock)
{
	Client* client = reinterpret_cast<Client*>(p);
	if (client == nullptr)
		return 0;

	bool bDisconnected = false;
	char buf[PACKET_SIZE];
	vector<char> recvBuf;

	while (client->GetIsAbleRecv())
	{
		ZeroMemory(buf, PACKET_SIZE);

		size_t totalSize = 0, dataSize = 0, pos = 0;
		int recvSize = 0;
		DataType type = DataType::NONE;
		// 처음 수신한 데이터이거나 아직 데이터를 다 받지 않은 상태라면 계속해서 버퍼에 저장
		while (type == DataType::NONE || totalSize < 1 + sizeof(size_t) + dataSize)
		{
			recvSize = recv(sock, buf, PACKET_SIZE, 0);

			if (recvSize < 0)
			{
				bDisconnected = true;
				break;
			}
			else
			{
				totalSize += recvSize;
				if (type == DataType::NONE)
				{
					type = static_cast<DataType>(buf[0]);

					if (static_cast<int>(type) <= 1)
					{
						bool result = buf[1];
						if (type == DataType::SIGNUP_INFO)
							client->ProcessSignUpResult(buf);
						else
							client->ProcessLoginResult(buf);
						break;
					}
					else
					{
						CopyMemory(&dataSize, &buf[1], sizeof(size_t));
						if (recvBuf.size() == 0)
						{
							size_t packetSize = 1 + sizeof(size_t) + dataSize;
							recvBuf.reserve(packetSize);
							recvBuf.insert(recvBuf.begin(), packetSize, 0);
						}
					}
				}
				CopyMemory(&recvBuf[pos], buf, recvSize);
				pos += recvSize;
			}
		}

		if (bDisconnected)
			break;
                // 데이터 크기만큼 데이터를 모두 수신했으면 패킷 처리하고 버퍼 초기화
		if (totalSize == 1 + sizeof(size_t) + dataSize)
		{
			client->ProcessPacket(&recvBuf[0], dataSize, type);
			recvBuf.clear();
		}
	}

	client->SendDisconnectedMessage();

	return 0;
}
```
<br>
    </div>
</details>

<details>
    <summary> 데이터 송신 코드 </summary>
    <div markdown="1">

```c++
void Client::SendText(const DataType type, const std::wstring& wStr)
{
	string text = UnicodeToMultyByte(wStr);

	size_t textSize = text.length();
	size_t packetSize = 1 + sizeof(size_t) + textSize;

	vector<char> buf(packetSize, 0);
	buf[0] = static_cast<int>(type);
	CopyMemory(&buf[1], &textSize, sizeof(size_t));
	CopyMemory(&buf[1 + sizeof(size_t)], &text[0], textSize);

	const bool result = Send(&buf[0], packetSize);
}
bool Client::Send(const char* buf, const size_t& size)
{
	if (mySocket != INVALID_SOCKET)
	{
                // 데이터 크기가 최대 패킷 크기 보다 작으면 한번에 전송
		if (size <= PACKET_SIZE)
		{
			int sentSize = 0;
			while (sentSize < size)
			{
				sentSize += send(mySocket, &buf[sentSize], (int)size, 0);
			}
		}
                // 데이터 크기가 최대 패킷 크기 보다 크면 최대 패킷 크기 만큼 나눠서 전송
		else
		{
			size_t totalSize = size, pos = 0;
			int sendSize = 0, sentSize = 0;

			while (totalSize > 0)
			{
				if (totalSize > PACKET_SIZE)
					sendSize = PACKET_SIZE;
				else
					sendSize = totalSize;

				sentSize = send(mySocket, &buf[pos], sendSize, 0);

				totalSize -= sentSize;
				pos += sentSize;
			}
		}
		return true;
	}
	else
		return false;
}
```
<br>
    </div>
</details>

### ⚙ 다양한 패킷 처리 및 MFC 컨트롤과 서버 사이의 데이터 중계
### 📄 코드

<details>
    <summary> 다양한 패킷 처리 코드 </summary>
    <div markdown="1">

```c++
void Client::ProcessPacket(const char* buf, const size_t& size, const DataType type)
{
	switch (type)
	{
	case DataType::ID:
	{
                // 새로 접속한 클라이언트의 아이디를 다이얼로그에 전달
		ownerDlg->SendMessage(MSG_UPDATE_ID_LIST, (WPARAM)&buf[1 + sizeof(size_t)], size);
		break;
	}
	case DataType::TEXT:
	{
                // 수신한 채팅 메시지 다이얼로그에 전달
		ownerDlg->SendMessage(MSG_RECV_TEXT, (WPARAM)&buf[1 + sizeof(size_t)], size);
		break;
	}
	case DataType::IMAGE_EXT:
	{
                // 다른 클라이언트의 프로필 이미지 파일 확장자 저장
		SaveImageName(buf, size);
		break;
	}
	case DataType::IMAGE:
	{
                // 다른 클라이언트의 프로필 이미지 파일 저장
		SaveImage(buf, size);
		break;
	}
	case DataType::IMAGE_REQUEST:
	{
                // 현재 없는 다른 클라이언트의 프로필 이미지 파일 요청
		SendImageRequestMessage(buf, size);
		break;
	}
	case DataType::DISCONNECTED_ID:
	{
                // 접속 종료한 클라이언트의 아이디 다이얼로그에 전달
		RemoveDisconnectedId(buf, size);
		break;
	}
	}
}

void Client::SaveImageName(const char* buf, const size_t& size)
{
	wstring wStr = MultiByteToUnicode(&buf[1 + sizeof(size_t)], size);
	wstringstream wss(wStr);
	wstring id, ext;
	wss >> id >> ext;
	idExtMap[id] = ext;
	lastImageName = id + L"." + ext;
}

void Client::SaveImage(const char* buf, const size_t& size)
{
	if (lastImageName.length() == 0)
		return;

	wstring filePath = pathName + L"\\" + myId;

	if (GetFileAttributes(filePath.c_str()) == INVALID_FILE_ATTRIBUTES)
	{
		if (!CreateDirectory(filePath.c_str(), NULL))
			return;
	}

	ofstream file(filePath + L"\\" + lastImageName, ios::binary | ios::out);
	file.write(&buf[1 + sizeof(size_t)], size);
	file.close();
}

void Client::SendImageRequestMessage(const char* buf, const size_t& size)
{
	SaveImage(buf, size);
	wstring imageName = lastImageName;
	const wchar_t* wStrPtr = &imageName[0];
	ownerDlg->SendMessage(MSG_RECV_TEXT, (WPARAM)&wStrPtr, (LPARAM)imageName.length());
}

void Client::RemoveDisconnectedId(const char* buf, const size_t& size)
{
	wstring id = MultiByteToUnicode(&buf[1 + sizeof(size_t)], size);
	const wchar_t* wchPtr = &id[0];
	ownerDlg->SendMessage(MSG_REMOVE_ID, (WPARAM)&wchPtr[0], (LPARAM)id.length());
	idExtMap.erase(id);
}
```
<br>
    </div>
</details>