### ⚙ 접속한 클라이언트의 아이디 추가 및 접속 종료한 클라이언트의 아이디 제거
<details>
    <summary> 리스트 컨트롤에 아이디 추가 및 제거 코드 </summary>
    <div markdown="1">

```c++
afx_msg LRESULT CMFCServerDlg::OnMsgClientLogin(WPARAM wParam, LPARAM lParam)
{
	std::string id("", lParam);
	CopyMemory(&id[0], (char*)wParam, lParam);

	CString cStr(id.c_str());

	listCtrl_Clients.InsertItem(listCtrl_Clients.GetItemCount(), cStr);

	return 0;
}


afx_msg LRESULT CMFCServerDlg::OnMsgRemoveId(WPARAM wParam, LPARAM lParam)
{
	const wchar_t* wchPtr = (wchar_t*)wParam;
	std::wstring idToRemove(wchPtr);

	for (int i = 0; i < listCtrl_Clients.GetItemCount(); i++)
	{
		CString id = listCtrl_Clients.GetItemText(i, 0);

		if (idToRemove == id.operator LPCWSTR())
			listCtrl_Clients.DeleteItem(i);
	}

	return 0;
}
```
<br>
    </div>
</details>