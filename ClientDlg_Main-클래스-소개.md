### ⚙ 에딧 컨트롤에 입력된 문자열 전달

<details>
    <summary> 에딧 컨트롤에 입력된 문자열 전달 코드 </summary>
    <div markdown="1">

```c++
void ClientDlg_Main::OnBnClickedButtonSend()
{
	if (auto shPtr = clientPtr.lock())
	{
		UpdateData(true);
		if (textBoxText.GetLength() > 0)
		{
			shPtr->SendText(DataType::TEXT, textBoxText.operator LPCWSTR());

			std::wstring wStr = textBoxText.operator LPCWSTR();
			const wchar_t* wchPtr = &wStr[0];
			parentDlg->SendMessage(MSG_SEND_TEXT, (WPARAM)&wchPtr[0], (LPARAM)wStr.length());

			CString text = L"[나] : " + textBoxText;
			listBox_Chat.InsertString(-1, text);
			textBoxText = L"";

			UpdateData(false);
		}
	}
}
```
<br>
    </div>
</details>

### ⚙ 프로필 이미지 설정
<details>
    <summary> 프로필 이미지 설정 코드 </summary>
    <div markdown="1">

```c++
void ClientDlg_Main::SetProfileImage(CImage& image)
{
	CRect rect;
	pictureCtrl_Profile.GetWindowRect(rect);

	CDC* dc;
	dc = pictureCtrl_Profile.GetDC();

	image.StretchBlt(dc->m_hDC, 0, 0, rect.Width(), rect.Height(), SRCCOPY);
}
```
<br>
    </div>
</details>

### ⚙ 리스트 컨트롤에서 클릭한 클라이언트의 프로필 이미지 창 생성

<details>
    <summary> 프로필 이미지 창 생성 코드 </summary>
    <div markdown="1">

```c++
void ClientDlg_Main::OnClickListClients(NMHDR* pNMHDR, LRESULT* pResult)
{
	LPNMITEMACTIVATE pNMItemActivate = reinterpret_cast<LPNMITEMACTIVATE>(pNMHDR);
	*pResult = 0;

	NM_LISTVIEW* pNMListView = (NM_LISTVIEW*)pNMHDR;

	int idx = pNMListView->iItem;
	
	CString cStr = listCtrl_Clients.GetItemText(idx, 0);
	std::wstring id = cStr.operator LPCWSTR();

	if (id.find(L"나") != std::wstring::npos)
		return;

	if (auto shPtr = clientPtr.lock())
	{
		std::wstring imageExt = shPtr->GetImageExt(id);
                // 해당 클라이언트의 이미지 파일이 없으면 서버에 요청
		if (imageExt.length() == 0)
		{
			shPtr->RequestImageToServer(id);
		}
		else
		{
			std::wstring filePath = shPtr->GetImagePath() + L"\\" + shPtr->GetMyId() + L"\\" + id + L"." + imageExt;
			ShowImage(filePath);
		}
	}
}

void ClientDlg_Main::ShowImage(const std::wstring& filePath)
{
	ClientDlg_ImagePopup* imagePopup = new ClientDlg_ImagePopup();
	imagePopup->Create(IDD_CLIENT_IMGPOPUP);
	imagePopup->ShowWindow(SW_SHOW);
	imagePopup->SetImage(filePath);
}
```
<br>
    </div>
</details>