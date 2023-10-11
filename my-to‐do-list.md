my temporary to-do list

- check find these functions in v83 if they haven't already been touched; these use get_screen_height in 95, which means they are related to resolution  
```C
__thiscall CWndMan::ResetOrgWindow(CWndMan *this)  
__userpurge CWnd::OnMoveWnd(CWnd *this@<ecx>, int a2@<edi>, int a3@<esi>, int l, int t)  
__thiscall CUIArtSpeakerSample::CUIArtSpeakerSample(CUIArtSpeakerSample *this, int nItemID, tagPOINT pt)  
__thiscall CUIContextMenu::CUIContextMenu(CUIContextMenu *this, ZXString<char> sCharacterName, tagPOINT pt, int bCantFollow)  
int __cdecl get_screen_height()			(originating function, likely doesnt exist in v83)  
  
__thiscall CUIToolTip::SetToolTip_Equip2(CUIToolTip *this, int x, int y, GW_ItemSlotEquip *pe1, GW_ItemSlotEquip *pe2, int bVertical, int nNpcShopTimeLimitedItemPeriod, int bSetItemView)  
  
__thiscall CUIToolTip::AddToolTip_SetItem(CUIToolTip *this, int x, int y, GW_ItemSlotEquip *pe, _com_ptr_t<_com_IIID<IWzGr2DLayer,&_GUID_6dc8c7ce_8e81_4420_b4f6_4b60b7d5fcdf> > pLayerEquip)  
  
_com_ptr_t<_com_IIID<IWzCanvas,&_GUID_7600dc6c_9328_4bff_9624_5b0f5c01179e> > *__thiscall CUIToolTip::MakeLayer(CUIToolTip *this, _com_ptr_t<_com_IIID<IWzCanvas,&_GUID_7600dc6c_9328_4bff_9624_5b0f5c01179e> > *result, int nLeft, int nTop, int bDoubleOutline, int bLogin, int bCharToolTip, unsigned int uColor, int bAdditional)  
  
__thiscall CSummoned::ProcessAttack(CSummoned *this, int tCur)  
__cdecl CScreenShot::SaveFullScreenToJpg(ZXString<char> *sFileName)  
__thiscall CMapLoadable::RestoreViewRange(CMapLoadable *this)  
__thiscall CMapLoadable::TransientLayer_Weather(CMapLoadable *this, ZXString<unsigned short> *sPath, int nType, int nDirection, int nSpeed)  
  
__thiscall CMapLoadable::MakeGrid(CMapLoadable *this, _com_ptr_t<_com_IIID<IWzGr2DLayer,&_GUID_6dc8c7ce_8e81_4420_b4f6_4b60b7d5fcdf> > pLayer, int type, int cx, int cy, int alpha, int nAnimate, int bObj, ZRef<ZList<_com_ptr_t<_com_IIID<IWzGr2DLayer,&_GUID_6dc8c7ce_8e81_4420_b4f6_4b60b7d5fcdf> > > > pList, unsigned int ulColor)  

__thiscall CInputSystem::Init(CInputSystem *this, HWND__ *hWnd, void **ahEvent)   

__thiscall CInputSystem::SetCursorPos(CInputSystem *this, int x, int y)  
 ```
  
  
  
  
  
- !!hard!!-find way to despawn cuiscreenmsg messages instead of letting it loop back to the bottom once max messages is reached, otherwise the re-used layers will fade at a faster time but appear below old messages, making the new messages fade faster and leaving an empty space with messages in the middle of the screen (note this also happens in vanilla client, but it's less noticeable with only 6 max messages)  
  
- change input using right mouse button to be the same sensitivity as right mouse button (for left handed ppl and those that just like to use right mouse button click)  
  
- way to detect if server msg is present from the client, and if it is, move the boss bar below the server message (low prio)  
  
- vrtop and bottom working for all maps, this means getting it to work with a custom vr top and bot (likely based on chosen resolution or some sort of map data) when maps lack vr top and bottom data (many old ones lack it, new ones have it and standard vrtop and vrbot edits work with those)  
  
- any way to make the background of maps scale better to resolution without editting it on a map per map basis (hard, not likely because map background is highly variable in how the elements are arranged)  
  
- remove limit of 15 letters when displaying gaining items with long names (considering not because 1280x720 already has display length issues with longer names)  
  
- memcpy for function (honestly probly wont be using that function again to update it, but it's on the list for code improvement)  
  
other potential vanilla bug fixes:   
-  patch character alliance info? is alliance info in character view broken?  
-  patch UI stat exp tool tip? is exp amount pop up (transparent black ###/### pop up) not working when hovering over certain UI?  