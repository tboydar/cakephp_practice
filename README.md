# CakePHP 文章管理練習

這份 2014 年的專案使用 [CakePHP 2.4.4](lib/Cake/VERSION.txt)，以文章的標題和內文示範控制器、模型與檢視如何分工。

## 追蹤一篇文章

[PostsController](app/Controller/PostsController.php) 透過 [Post 模型](app/Model/Post.php) 讀寫文章。可以從這四個動作對照畫面。

| 動作 | 對應檢視 | 觀察重點 |
| --- | --- | --- |
| `index` | [列表](app/View/Posts/index.ctp) | 取得文章清單 |
| `view` | [單篇](app/View/Posts/view.ctp) | 依文章 ID 查詢 |
| `add` | [新增](app/View/Posts/add.ctp) | 儲存表單並回到列表 |
| `edit` | [編輯](app/View/Posts/edit.ctp) | 載入原始資料並更新同一筆文章 |

## 如何判斷同一個 save() 會新增還是更新？

比較 [新增表單](app/View/Posts/add.ctp) 和 [編輯表單](app/View/Posts/edit.ctp)。兩者都有 `title` 和 `body`，關鍵差異出現在 [PostsController](app/Controller/PostsController.php)。

- `add()` 收到 POST 後先呼叫 `create()`，準備新增一筆文章。
- `edit($id)` 先查出文章。找不到時丟出 `NotFoundException`。收到 POST 或 PUT 時，控制器在儲存前將模型的 `id` 設為該文章的主鍵。
- 若更新失敗且請求帶有非空的表單資料，最後的條件判斷會保留使用者剛輸入的內容，方便修正。

可對照 [CakePHP 2 儲存資料的規則](https://book.cakephp.org/2/en/models/saving-your-data.html)，再沿著程式找出只有儲存成功時才會執行的重新導向。

## 重現範圍

儲存庫未收錄 `app/Config/` 和當時的文章資料庫。若要在隔離環境重建，請先參考 [框架設定範本](lib/Cake/Console/Templates/skel/Config/) 與 [忽略規則](.gitignore)，使用本機設定與測試資料。原始筆記中提到的登入功能仍屬後續構想。

## 來源

- [CakePHP 授權](lib/Cake/LICENSE.txt) 及 [DebugKit](app/Plugin/debug_kit/README.md) 隨專案保存。
- 早期開發筆記另提及 [crazylion 的 Vim 設定](https://github.com/crazylion/my-dot-file)、[Vundle](https://github.com/gmarik/vundle) 和 [Pathogen](https://github.com/tpope/vim-pathogen)。這些是當時的編輯器工具。
