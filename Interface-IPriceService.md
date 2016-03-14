
PriceDto createPriceForArticleId(PriceDto priceDto, int idArticle);

	BigDecimal findPriceByArticleId(int id);
	
	PriceDto findPriceById(int id);
	
	void updatePrice(PriceDto priceDto);
	
	void deletePrice(PriceDto priceDto);