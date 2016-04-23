````
<Header>
	<Logo/>
	<SearchBar />
	<Menu >
		<BrowserLink />
	</Menu> 
	<ConditionalLinks>
		<LoggedOutLinks>
			<SignInLink />
			<SignUpLink />
		<LoggedOutLinks/>
		<LoggedInLinks>
			<SubscriptionsLink />
			<Notifications />
			<ProfileLink />
		<LoggedInLinks/>
	<ConditionalLinks>
</Header>
<PageContent>
	<TitleBar>
		<NavigationTabs>
			<HomeLink />
			<SubscriptionsLink />
			<DiscussionLink />
			<HistoryLink />
		</NavigationTabs>
		<MediaSelectors>
			<MangaSelector />
			<AnimeSelector />
			<LigthNovelSelector />
		</MediaSelectors>
	</TitleBar>
	<MainContent>
		<RecentUpdatesList>
			<ListTitle/>
			<List />
		</RecentUpdatesList>
		<ContinueList>
			<ListTitle/>
			<List />
		</ContinueList>
		<SystemRecommendationList>
			<ListTitle/>
			<List />
		</SystemRecommendationList>
		<FriendsSuggestionList>
			<ListTitle/>
			<List />
		</FriendsSuggestionList>
	</MainContent>
</PageContent>
<Footer />
````