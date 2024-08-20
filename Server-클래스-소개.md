### ⚙ 클라이언트와 데이터 송수신 및 브로드캐스팅

<details>
    <summary> 데이터 수신 코드 </summary>
    <div markdown="1">

```c++
void Server::WorkerThread()
{
	int result;
	DWORD recvBytes;
	SocketInfo* completionKey;
	SocketInfo* recvSocketInfo;

	while (bRecv)
	{
		EnterCriticalSection(&critsecWork);
		result = GetQueuedCompletionStatus(iocpHandle, &recvBytes, (PULONG_PTR)&completionKey, (LPOVERLAPPED*)&recvSocketInfo, INFINITE);
		LeaveCriticalSection(&critsecWork);
		if (!result || !recvBytes)
		{
			RemoveDisconnectedClient(recvSocketInfo);
			continue;
		}

		if (recvSocketInfo == nullptr)
			continue;

		recvSocketInfo->wsaBuf.len = recvBytes;

		char* recvBuf = recvSocketInfo->wsaBuf.buf;
		PacketInfo& packetInfo = recvSocketInfo->packetInfo;

		if (packetInfo.type == DataType::NONE || packetInfo.totalSize < packetInfo.dataSize + 1 + sizeof(size_t))
		{
			packetInfo.totalSize += recvBytes;
			if (packetInfo.type == DataType::NONE)
			{
				packetInfo.type = static_cast<DataType>(recvBuf[0]);
				CopyMemory(&packetInfo.dataSize, &recvBuf[1], sizeof(size_t));

				if (packetInfo.tempBuf.size() == 0)
				{
					size_t packetSize = 1 + sizeof(size_t) + packetInfo.dataSize;
					packetInfo.tempBuf.reserve(packetSize);
					packetInfo.tempBuf.insert(packetInfo.tempBuf.begin(), packetSize, 0);
				}
			}
			CopyMemory(&packetInfo.tempBuf[packetInfo.pos], recvBuf, recvBytes);
			packetInfo.pos += recvBytes;
		}

		if (packetInfo.totalSize == packetInfo.dataSize + 1 + sizeof(size_t))
		{
			ProcessPacket(recvSocketInfo, packetInfo);
			InitializePacketInfo(packetInfo);
		}

		Recv(recvSocketInfo);
	}
}
```
<br>
    </div>
</details>

<details>
    <summary> 데이터 송신 및 브로드캐스팅 코드 </summary>
    <div markdown="1">

```c++
void Server::Send(SocketInfo* socketInfo, const char* buf, const size_t& size)
{
	if (size <= PACKET_SIZE)
	{
		int sentSize = 0;
		while (sentSize < size)
		{
			sentSize += send(socketInfo->socket, &buf[sentSize], size, 0);
		}
	}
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

			sentSize = send(socketInfo->socket, &buf[pos], sendSize, 0);

			totalSize -= sentSize;
			pos += sentSize;
		}
	}
}

void Server::Broadcast(const char* buf, const size_t& size, const int skipNumber)
{
	for (auto& pair : clientsSocketMap)
	{
		if (pair.first == skipNumber)
			continue;

		Send(pair.second, buf, size);
	}
}
```
<br>
    </div>
</details>

### ⚙ 클라이언트의 채팅 메시지 브로드캐스팅
<details>
    <summary> 채팅 메시지 브로드캐스팅 코드 </summary>
    <div markdown="1">

```c++
void Server::BroadcastText(SocketInfo* socketInfo, const char* buf, const size_t& size)
{
	wstring id = L"[" + idMap[socketInfo->number] + L"] : ";
	wstring text = MultiByteToUnicode(buf, size);
	vector<char> sendBuf;
	size_t packetSize = 0;
	WriteStringToBuffer(id + text, DataType::TEXT, sendBuf, packetSize);

	Broadcast(&sendBuf[0], packetSize, socketInfo->number);
}

void Server::WriteStringToBuffer(const wstring& wStr, const DataType type, std::vector<char>& buf, size_t& packetSize)
{
	string str = UnicodeToMultiByte(wStr);
	size_t dataSize = str.length();
	packetSize = 1 + sizeof(size_t) + dataSize;
	buf = vector<char>(packetSize, 0);
	buf[0] = static_cast<int>(type);
	CopyMemory(&buf[1], &dataSize, sizeof(size_t));
	CopyMemory(&buf[1 + sizeof(size_t)], &str[0], dataSize);
}
```
<br>
    </div>
</details>

### ⚙ 이미지 파일 수신, 저장 및 브로드캐스팅
<details>
    <summary> 이미지 파일 수신, 저장 및 브로드캐스팅 코드 </summary>
    <div markdown="1">

```c++
void Server::RecvImage(const int clientNumber, const char* buf, const size_t& size)
{
	// 파일 저장
	wstring imageName = pathName + L"\\" + idMap[clientNumber] + L"." + profileImageExtMap[clientNumber];
	ofstream file(imageName, ios::binary | ios::out);
	file.write(&buf[1 + sizeof(size_t)], size);
	file.close();

	BroadcastImage(clientNumber, buf, size);
}

void Server::BroadcastImage(const int clientNumber, const char* buf, const size_t& size)
{
	if (clientsSocketMap.size() == 1)
		return;

	wstring wStr = idMap[clientNumber] + L" " + profileImageExtMap[clientNumber];
	string str = UnicodeToMultiByte(wStr);

	size_t dataSize = str.length();
	size_t packetSize = 1 + sizeof(size_t) + dataSize;

	vector<char> sendBuf(packetSize, 0);

	sendBuf[0] = static_cast<int>(DataType::IMAGE_EXT);
	CopyMemory(&sendBuf[1], &dataSize, sizeof(size_t));
	CopyMemory(&sendBuf[1 + sizeof(size_t)], &str[0], str.length());

        // 파일 확장자 및 아이디 먼저 전달
	Broadcast(&sendBuf[0], packetSize, clientNumber);

	std::this_thread::sleep_for(100ms);

	int a = buf[0];
	Broadcast(buf, size, clientNumber);
}
```
<br>
    </div>
</details>

### ⚙ 클라이언트가 요청한 이미지 파일 찾아서 전달
<details>
    <summary> 요청 이미지 파일 전달 코드 </summary>
    <div markdown="1">

```c++
void Server::FindImageAndSend(SocketInfo* socketInfo, const char* buf, const size_t& size)
{
	wstring id = MultiByteToUnicode(buf, size);
	wstring imageExt;
	for (auto& pair : idMap)
	{
		if (pair.second == id)
		{
			if (profileImageExtMap.find(pair.first) == profileImageExtMap.end())
				return;
			else
			{
				imageExt = profileImageExtMap[pair.first];
				break;
			}
		}
	}

	wstring imageName = id + L"." + imageExt;
	ifstream file(imageName, ios::binary | ios::in);
	if (file.is_open())
	{
		wstring wStr = id + L" " + imageExt;
		vector<char> sendBuf;
		size_t packetSize = 0;
		WriteStringToBuffer(wStr, DataType::IMAGE_EXT, sendBuf, packetSize);

		Send(socketInfo, &sendBuf[0], packetSize);

		std::this_thread::sleep_for(100ms);

		vector<char> fileBuf;
		size_t sendSize = 0;
		ImageToBytes(fileBuf, imageName, imageExt, sendSize);

		Send(socketInfo, &fileBuf[0], sendSize);
	}
}
```
<br>
    </div>
</details>

### ⚙ 연결 종료된 클라이언트 아이디 삭제 및 브로드캐스팅
<details>
    <summary> 연결 종료된 클라이언트 아이디 삭제 및 브로드캐스팅 코드 </summary>
    <div markdown="1">

```c++
void Server::RemoveDisconnectedClient(SocketInfo* socketInfo)
{
	EnterCriticalSection(&critsecWork);

        연결 종료한 클라이언트의 아이디 브로드캐스팅
	if (idMap.find(socketInfo->number) != idMap.end())
	{
		const wstring id = idMap[socketInfo->number];
		vector<char> sendBuf;
		size_t packetSize = 0;
		WriteStringToBuffer(id, DataType::DISCONNECTED_ID, sendBuf, packetSize);

		Broadcast(&sendBuf[0], packetSize, socketInfo->number);

		const wchar_t* wchPtr = &id[0];
		ownerDlg->SendMessage(MSG_REMOVE_ID, (WPARAM)&wchPtr[0], (LPARAM)id.length());

		idMap.erase(socketInfo->number);
	}

        // 소켓 제거
	if (clientsSocketMap.find(socketInfo->number) != clientsSocketMap.end())
	{
		if (socketInfo->socket != INVALID_SOCKET)
		{
			closesocket(socketInfo->socket);
		}
		clientsSocketMap.erase(socketInfo->number);
		if (socketInfo)
		{
			delete socketInfo;
			socketInfo = nullptr;
		}
	}

	LeaveCriticalSection(&critsecWork);
}
```
<br>
    </div>
</details>

### ⚙ 서버 종료 시 자원 반환
<details>
    <summary> 서버 종료 시 자원 반환 코드 </summary>
    <div markdown="1">

```c++
void Server::ShutdownServer()
{
	bRecv = bAccept = false;

	WSACleanup();

	DeleteCriticalSection(&critsecWork);

	for (auto& pair : clientsSocketMap)
	{
		SocketInfo* socketInfo = pair.second;
		if (socketInfo->socket != INVALID_SOCKET)
		{
			closesocket(socketInfo->socket);
		}
		if (socketInfo)
		{
			delete socketInfo;
			socketInfo = nullptr;
		}
	}
	clientsSocketMap.clear();

	closesocket(listenSocket);
	if (accepterThread)
	{
		if (accepterThread->joinable())
			accepterThread->join();
	
		delete accepterThread;
		accepterThread = nullptr;
	}

	for (HANDLE* workerThread : workerThreads)
	{
		if (workerThread)
		{
			CloseHandle(workerThread);
			workerThread = nullptr;
		}
	}
	workerThreads.clear();

	dbPtr->Close();
}
```
<br>
    </div>
</details>