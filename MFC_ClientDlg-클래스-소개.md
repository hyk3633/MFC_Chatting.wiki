# MFC_ClientDlg

### ⚙ 하위 다이얼 로그 생성
### 📄Code

<details>
    <summary> 하위 다이얼 로그 생성 코드 </summary>
    <div markdown="1">

```c++
BOOL CMFCClientDlg::OnInitDialog()
{
	CDialogEx::OnInitDialog();

	SetIcon(m_hIcon, TRUE);			
	SetIcon(m_hIcon, FALSE);

	DeactivateMenu();

	bool result = false;
	clientPtr = std::make_shared<Client>();
	if (clientPtr)
	{
		if (clientPtr->InitSocket())
		{
			clientPtr->SetDlg(this);
			result = clientPtr->StartSocket();
			if (!result) AfxMessageBox(L"실패");
		}
	}

	CRect rect;
	tabCtrl.GetWindowRect(rect);
	tabCtrl.InsertItem(0, L"로그인");
	tabCtrl.InsertItem(1, L"회원가입");
	tabCtrl.SetCurSel(0);

	loginTab = new ClientDlg_LoginTab(this);
	loginTab->Create(IDD_LOGIN, &tabCtrl);
	loginTab->SetClient(clientPtr);
	loginTab->MoveWindow(0, 20, rect.Width(), rect.Height() - 20);
	loginTab->ShowWindow(SW_SHOW);

	signUpTab = new ClientDlg_SignUpTab(this);
	signUpTab->Create(IDD_SIGNUP, &tabCtrl);
	signUpTab->SetClient(clientPtr);
	signUpTab->MoveWindow(0, 20, rect.Width(), rect.Height() - 20);
	signUpTab->ShowWindow(SW_HIDE);

	mainTab = new ClientDlg_Main(this);
	mainTab->Create(IDD_CLIENT_MAIN, &tabCtrl);
	mainTab->SetClient(clientPtr);

	return result;
}

void CMFCClientDlg::CreateMainWindow()
{
	bMain = true;

	loginTab->ShowWindow(SW_HIDE);
	loginTab->DestroyWindow();
	signUpTab->ShowWindow(SW_HIDE);
	signUpTab->DestroyWindow();

	CRect wndRect;
	GetWindowRect(wndRect);
	MoveWindow(wndRect.left, wndRect.top, MAIN_X, MAIN_Y);

	CRect tabRect;
	tabCtrl.DeleteAllItems();
	tabCtrl.GetWindowRect(tabRect);
	tabCtrl.InsertItem(0, L"채팅");
	tabCtrl.SetCurSel(0);

	CRect mainTabRect;
	mainTab->GetWindowRect(mainTabRect);
	mainTab->ShowWindow(SW_SHOW);
	mainTab->MoveWindow(0, 20, mainTabRect.Width(), mainTabRect.Height());
}
```
<br>
    </div>
</details>

### ⚙ 클라이언트의 메시지 처리
### 📄Code

<details>
    <summary> 클라이언트 메시지 처리 코드 </summary>
    <div markdown="1">

```c++
// 회원가입 결과 메시지
afx_msg LRESULT CMFCClientDlg::OnMsgSignupResult(WPARAM wParam, LPARAM lParam)
{
	const char* buf = (char*)wParam;
	buf[0] ? AfxMessageBox(L"가입 성공") : AfxMessageBox(L"가입 실패");
	return 0;
}

// 로그인 결과 메시지
afx_msg LRESULT CMFCClientDlg::OnMsgLoginResult(WPARAM wParam, LPARAM lParam)
{
	const char* buf = (char*)wParam;
	const bool result = buf[0];

	if (result)
	{
		AfxMessageBox(L"로그인 성공");
		std::wstring id = clientPtr->GetMyId() + L" (나)";
		mainTab->AddId(id);
		CreateMainWindow();
		ActivateMenu();
	}
	else
	{
		AfxMessageBox(L"로그인 실패");
	}

	return 0;
}

// 채팅 텍스트 수신 메시지
afx_msg LRESULT CMFCClientDlg::OnRecvText(WPARAM wParam, LPARAM lParam)
{
	const char* buf = (char*)wParam;
	int size = (int)lParam;

	std::wstring wStr = Client::MultiByteToUnicode(&buf[0], size);

	mainTab->AddTextToListBox(wStr.c_str());
	chatLog += wStr + L"\n";

	return 0;
}

// 서버와 연결 종료 메시지
afx_msg LRESULT CMFCClientDlg::OnMsgDisconnected(WPARAM wParam, LPARAM lParam)
{
	AfxMessageBox(L"서버와 연결이 종료되었습니다.");
	clientPtr.reset();
	SendMessage(WM_CLOSE);
	return 0;
}

// 접속 종료한 클라이언트 아이디 제거 메시지
afx_msg LRESULT CMFCClientDlg::OnMsgRemoveId(WPARAM wParam, LPARAM lParam)
{
	const wchar_t* wchPtr = (wchar_t*)wParam;
	std::wstring idToRemove(wchPtr);

	mainTab->RemoveId(idToRemove);

	return 0;
}
```
<br>
    </div>
</details>

### ⚙ 대화 내용 저장 및 불러오기
### 📄Code

<details>
    <summary> 대화 내용 저장 및 불러오기 코드 </summary>
    <div markdown="1">

```c++
void CMFCClientDlg::OnMenuFileImport()
{
	CString fileFilter = _T("Text Files (*.txt)|*.txt|All Files (*.*)|*.*||");
	CFileDialog dlg(TRUE, NULL, NULL, OFN_HIDEREADONLY | OFN_FILEMUSTEXIST, fileFilter);
	if (IDOK == dlg.DoModal())
	{
		CString pathName = dlg.GetPathName();

		std::wifstream file(pathName);
		file.imbue(std::locale("ko_KR.utf8"));

		if (file.is_open()) {
			std::wstring line;
			while (std::getline(file, line))
			{
				mainTab->AddTextToListBox(line.c_str());
				chatLog += line;
			}

			file.close();
		}
		else
		{
			AfxMessageBox(_T("파일 열기에 실패하였습니다."));
		}
	}
	else
	{
		AfxMessageBox(_T("파일 열기에 실패하였습니다."));
	}
}


void CMFCClientDlg::OnMenuFileExport()
{
	CString fileFilter = _T("텍스트 (*.txt)");
	CString defaultFilter = _T("txt");
	CFileDialog dlg(FALSE, defaultFilter, NULL, OFN_OVERWRITEPROMPT, fileFilter);
	if (IDOK == dlg.DoModal())
	{
		CString pathName = dlg.GetPathName();

		std::wofstream file(pathName, std::ios::out | std::ios::binary);
		if (file.is_open()) {
			
			file.imbue(std::locale("ko_KR.utf8"));
			file << chatLog << std::endl;
			file.close();
		}
	}
} 
```
<br>
    </div>
</details>

### ⚙ 프로필 사진 설정
### 📄Code

<details>
    <summary> 프로필 사진 설정 코드 </summary>
    <div markdown="1">

```c++
void CMFCClientDlg::OnMenuSetProfileImage()
{
	CString fileFilter = _T(" Image Files (*.bmp;*.jpg;*.png) |*.bmp;*.jpg;*.png| All Files(*.*)|*.*||");

	CFileDialog dlg(true, nullptr, nullptr, OFN_FILEMUSTEXIST | OFN_HIDEREADONLY, fileFilter, this);
	if (dlg.DoModal() == IDOK)
	{
		CString file_path = dlg.GetPathName();
		CString file_ext = dlg.GetFileExt();
		file_ext = file_ext.MakeUpper();

		CImage image;
		image.Load(file_path);
		mainTab->SetProfileImage(image);

		clientPtr->SendImage(file_path.operator LPCWSTR(), file_ext.operator LPCWSTR(), DataType::IMAGE);
	}
}
```
<br>
    </div>
</details>