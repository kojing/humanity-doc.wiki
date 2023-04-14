# LabCommunityBaseCategory

```csharp

    public class LabCommunityBaseCategory : LabCommunityBehaviour, ILabCommunityScrollModule, IDisposable
    {
        public virtual bool InDrag => false;

        public int Index => _index;
        public bool Enable => categoryData != null && categoryData.FilterDatas.Count > 0;

        public bool IsShow => _isShow;

        public Vector2 Position => -rect.anchoredPosition - Vector2.up * (LabCommunityController.ScreenHeight - Height) / 2;

        public int Height => _height;

        public List<StageSummaryData> Datas => categoryData.FilterDatas;

        public LabCommunityBaseCard CurrentSelectCard => GetCurrentCard();

        public int CurrentCardIndex => _currentCardIndex;

        public LabCommunityPageBehaviour manager;
        public LabCommunityCategoryData categoryData;
        public List<LabCommunityBaseCard> cards;
        public RectTransform cardRoot;

        [SerializeField] protected RectTransform rect = default;

        protected List<Vector2> cardPosition;
        protected int _currentCardIndex = 0;
        protected int _height = 400;
        protected bool _isShow = true;
        protected int _index = 0;
        protected int _defHeight;

        protected CancellationToken destroyToken => this.GetCancellationTokenOnDestroy();

        protected CancellationTokenSource GetLinkedDestroyTokenSource(CancellationToken _token)
        {
            return CancellationTokenSource.CreateLinkedTokenSource(destroyToken, _token);
        }

        protected virtual LabCommunityBaseCard GetCurrentCard()
        {
            if (cards == null || cards.Count == 0) {
                //_currentCardIndex = -1;
                return null;
            }

            int index = _currentCardIndex % cards.Count;
            return cards[index];
        }

        public virtual void Select(int num, bool useTransition)
        {
            if (cards == null || cards.Count == 0) return;
            SetCurrentSelectCard(num);
            CurrentSelectCard.Select();

            if (manager.CurrentModuleIndex != Index) {
                manager.Select(Index, true);
            }
        }

        public virtual void DeSelect()
        {

        }

        protected virtual void SetCurrentSelectCard(int num)
        {
            int cardNum = num % cards.Count;
            _currentCardIndex = cardNum;
        }

        public void SetPosition(int posY)
        {
            Vector2 pos = rect.anchoredPosition;
            pos.y = posY;
            rect.anchoredPosition = pos;
        }

        public void SetHeight(int height)
        {
            _defHeight = height;
            _height = height;
        }

        public override void DoUpdate()
        {

        }

        public override void Show()
        {
            if (_isShow) return;
            _isShow = true;
            gameObject.SetActive(true);
        }

        public override void Hide()
        {
            if (!_isShow) return;
            _isShow = false;
            gameObject.SetActive(false);
        }

        public override void Dispose()
        {
            if (cards == null || cards.Count == 0) return;
            cards.ForEach(c => c.Dispose());
        }

        public override void Resize()
        {

        }

        public void ResetSelect()
        {
            SetCurrentSelectCard(0);
        }

        public override void OnChangeDevice(Control.ControlType type, bool pointerActive)
        {
            cards.ForEach(c => c.OnChangeDevice(type, pointerActive));
        }
    }
}
```