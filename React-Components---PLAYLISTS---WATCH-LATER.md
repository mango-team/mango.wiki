````
<Subscriptions>
	<SubscriptionsHeader>
		<FilterComponent>
			<DescriptionLabel/>
			<Filter/>
		</FilterComponent>
		<ViewSelector>
			<GalleryView />
			<ListView />
		</ViewSelector>
		<SubscriptionsSearch />
	</SubscriptionsHeader>	
	<View>
		<List>
			<!-- LIST OF SubscriptionTile -->
			<SubscriptionTile>
				<HoverPopup>
					<HoverableContent>
						<TileHeader>
							<TileTitle/>
							<DeleteButton />
						</TileHeader>
						<TileImage/>
					</HoverableContent>
					<DescriptionPopup>
						<Description /> <!-- TODO -->
					</DescriptionPopup>
				</HoverPopup>
			</SubscriptionTile>				
		</List>
		<LoadMoreItems />
	</View>
</Subscriptions>

````