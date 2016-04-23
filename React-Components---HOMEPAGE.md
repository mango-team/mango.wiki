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
			<PlaylistsLink />
			<SubscriptionsLink />
			<DiscussionLink />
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
			<NavigableList>
				<PreviousElements />
				<List>
					<!-- LIST OF TILES (5) -->
					<Tile>
						<HoverPopup>
							<HoverableContent>
								<TileHeader>
									<Rating />
									<WatchLater />
									<Subscriptions>
										<NumberOfSubscriptions />
										<Subscribe />
									</Subscriptions>
								</TileHeader>
								<TileImage/>
								<TileTitle/>
							</HoverableContent>
							<DescriptionPopup>
								<Description /> <!-- TODO -->
							</DescriptionPopup>
						</HoverPopup>
					</Tile>				
				</List>
				<NextElements />
			</NavigableList>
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